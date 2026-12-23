# HarmonyOS 应用权限申请：system_grant 与 user_grant 的差异、module.json5 声明、动态申请与再次引导

**让编码 Agent 先按官方权限列表确认授权方式，再在 module.json5 正确声明，运行时用 checkAccessToken / requestPermissionsFromUser 按需申请，并在用户拒绝后走设置引导或 requestPermissionOnSetting**

> 作者：Loong (SSLoong) | 日期：2026-12-23

编码 Agent 接鸿蒙权限需求时，常见的错误不是「会不会调一个 API」，而是把两套授权方式当成一回事：在 `module.json5` 里只写了 `name`，对 `user_grant` 漏 `reason` / `usedScene`，上架校验被驳回；对 `system_grant` 却以为还要 `requestPermissionsFromUser` 弹窗；调用了相机 / 定位等受保护接口，却从未在运行前 `checkAccessToken`；把用户曾经点过「允许」当成永久授权，忽略用户可能在系统设置里撤销；用户拒绝后反复 `requestPermissionsFromUser`，官方写明将无法再次弹窗；在 `onWindowStageCreate` 里早于 `loadContent` / `setUIContent` 结束就申请权限，导致调用失败。还有一类更隐蔽：多 HAP 工程在 entry 与 feature 里重复声明同一权限且 `reason` 不一致；需要受限开放权限（ACL）却按普通开放权限只声明不审批就访问接口。

本工作流约定：先根据目标 API 或权限列表确认权限名与授权方式（`system_grant` / `user_grant`，以及官方列出的 `manual_settings`）；在对应模块的 `module.json5` 的 `requestPermissions` 中声明；`user_grant` 在业务触发点用 `abilityAccessCtrl.AtManager` 先检查再申请；处理 `authResults` 与用户拒绝后的二次引导；最后把可复制的上下文约束和验收清单交给编码 Agent。

下文的授权方式、声明字段、运行时约束与 API 行为均来自华为 HarmonyOS 官方文档核对。工程 API 版本未确认时，不要随意使用带版本标记的接口，也不要编造官方没写的参数、错误码语义或权限开放范围。

---

## 目标

- 改动前根据官方「需要权限」字段或权限列表，确认权限名称与授权方式（`system_grant` / `user_grant` / `manual_settings`）
- 按官方对比说清 `system_grant`（安装时系统授予）与 `user_grant`（声明 + 运行时弹窗）的操作路径差异
- 在 `module.json5` 的 `requestPermissions` 中正确填写 `name`；对 `user_grant` / `manual_settings` 填写合规的 `reason` 与 `usedScene`
- 访问受保护接口前用 `checkAccessToken` 核对授权状态；`user_grant` 用 `requestPermissionsFromUser` 按需申请，并解析 `authResults`
- 用户拒绝授权后，按官方约束引导至系统设置，或在满足前提时调用 `requestPermissionOnSetting`（API version 12 起）
- 受限开放权限、ACL 跨级申请仅作边界提示，不代替华为开发者中心的审批流程
- 改动后让 Agent 回传声明位置、申请时机、拒绝分支与自检表，并在真机 / 模拟器上走通允许 / 拒绝 / 二次引导

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 新增网络、蓝牙配置等 `system_grant` 开放权限 | 在 `module.json5` 声明后即可访问对应接口，无需运行时弹窗（仍须满足官方权限开放范围） |
| 相机、麦克风、位置等 `user_grant` 开放权限 | 声明 `reason` / `usedScene` 后，在功能触发点动态申请 |
| Agent 只改了业务代码调用定位 / 相机，却未声明权限或未运行时申请 | 按本工作流补声明与 `checkAccessToken` → `requestPermissionsFromUser` 链路 |
| 用户首次拒绝后，再次进入功能无弹窗、接口仍失败 | 按官方说明改走设置引导或 `requestPermissionOnSetting`，不要循环 `requestPermissionsFromUser` |
| 多 HAP（entry + feature）同一权限的 `reason` 不一致 | 对照 [Stage 模块化工作流](./stage-modularization-hap-hsp-har.md) 与官方多 HAP 说明，保证场景描述完整一致 |
| 权限属于受限开放列表，需 ACL / 开发者中心审批 | 先走「申请使用受限权限」路径，再声明与（若为 `user_grant`）运行时申请 |
| 与页面生命周期相关的申请时机（如 `onWindowStageCreate`） | 交叉对照本工作流 Step 3 与 [Navigation 工作流](./arkui-navigation-routing.md) 中的 Ability / 页面加载顺序，不要在 `loadContent` 完成前申请 |

不适合本工作流单独兜住的情况：具体某个受限权限的审批材料模板、证书与 APL 等级变更、以及替代方案（如联系人 Picker 免申请权限读通讯录）。那些以官方权限列表与专项指南为准；本工作流聚焦「开放权限」下 `system_grant` 与 `user_grant` 的标准链路。

---

## 步骤

### Step 1: 确认权限名、授权方式与操作路径

人工先确认这些事实，再让 Agent 改配置或代码：

1. 目标能力对应的权限名（API 文档中的「需要权限」或 `@permission` 字段）。
2. 在官方权限列表中核对授权方式：`system_grant`、`user_grant`，或 `manual_settings`（官方说明自 API version 21 起支持，无法在弹窗中授权，须用户在系统设置中开启）。
3. 权限属于「开放」还是「受限开放」：
   - **开放 + system_grant**：声明权限 → 访问接口。
   - **开放 + user_grant**：声明权限 → 向用户申请授权 → 访问接口。
   - **受限开放**：须先「申请使用受限权限（ACL 权限）」→ 再声明 →（若为 `user_grant`）运行时申请 → 访问接口。
4. 是否存在权限组 / 子权限组合申请（如精确位置须与模糊位置组合，官方在向用户申请授权章节有说明）。
5. 工程是否为多 HAP：entry 已声明的权限无需在 feature 重复添加，但多包 `reason` 须场景完整且一致。

官方操作路径对照（摘要，见「选择申请权限的方式」）：

| 权限类型 | 授权方式 | 操作路径 |
|----------|----------|----------|
| 开放权限（系统授权） | system_grant | 声明权限 > 访问接口 |
| 开放权限（用户授权） | user_grant | 声明权限 > 向用户申请授权 > 访问接口 |
| 受限开放权限（系统授权） | system_grant | 申请使用受限权限 > 声明权限 > 访问接口 |
| 受限开放权限（用户授权） | user_grant | 申请使用受限权限 > 声明权限 > 向用户申请授权 > 访问接口 |

**给 Agent 的提示**：

```markdown
先不要改代码。根据我提供的目标功能与已打开文件，列出：

1. 计划使用的每个权限常量名（ohos.permission.*）
2. 每个权限在官方列表中的授权方式：system_grant / user_grant / manual_settings
3. 是否为受限开放权限、是否需 ACL / 开发者中心审批
4. 是否属于权限组、是否需要多个子权限一起申请
5. 工程是否为多 HAP；声明计划落在哪个 module.json5

不确定的权限名或开放范围标出来，不要猜，也不要把 Android runtime permission 心智原样套过来。
```

---

### Step 2: 在 module.json5 的 requestPermissions 中声明

官方要求：应用在 `module.json5` 的 `requestPermissions` 标签中**逐个**声明所需权限，否则无法获得授权，且可能导致上架驳回。

#### 字段说明（依据「声明权限」）

| 属性 | 含义 | 备注 |
|------|------|------|
| name | 系统已定义的权限名称 | 必填 |
| reason | 申请权限的原因 | 申请 `user_grant` / `manual_settings` 时**必填**；格式 `$string:xxx`，须在 `string.json` 配置对应资源；须符合官方「权限使用理由」文案规范 |
| usedScene | 使用场景：`abilities`（使用该权限的 UIAbility / ExtensionAbility 名称数组）、`when`（`inuse` 或 `always`） | 申请 `user_grant` / `manual_settings` 时**必填**；其他情况选填 |

要点：

- `system_grant` 的开放权限（官方样例如 `ohos.permission.USE_BLUETOOTH`）：`reason` / `usedScene` **选填**。
- `user_grant`（官方样例如 `ohos.permission.LOCATION`）：`reason` 与 `usedScene` **必填**。
- 多 HAP：entry 已声明的权限无需在 feature 重复添加；feature 已声明的也无需在 entry 重复。权限对整个应用生效。
- 面向用户弹窗时，`user_grant` 常以**权限组**形式展示；`reason` 文案仍须逐权限在配置中声明，并满足多 HAP 场景完整性要求。

#### 声明样例（示意，权限名请按实际需求替换）

```json5
{
  "module": {
    "requestPermissions": [
      {
        "name": "ohos.permission.USE_BLUETOOTH"
      },
      {
        "name": "ohos.permission.APPROXIMATELY_LOCATION",
        "reason": "$string:approximately_location_permission_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "inuse"
        }
      },
      {
        "name": "ohos.permission.LOCATION",
        "reason": "$string:location_permission_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "inuse"
        }
      }
    ]
  }
}
```

**给 Agent 的提示**：

```markdown
在 [模块路径]/module.json5 中补充或修正 requestPermissions。

必须遵守：
- 每个权限一个对象，name 与官方列表一致
- user_grant / manual_settings：补全 reason（$string:… 且 string.json 有对应项）与 usedScene.abilities / usedScene.when（inuse 或 always）
- system_grant 开放权限：至少 name；不要为 system_grant 编造必须的 reason
- 多 HAP 不重复声明已在其他模块声明过的同一权限；多包 reason 场景描述保持一致且完整
- 不要声明目标功能不需要的权限（最小化原则）

改完后列出：新增/修改的权限名、reason 资源键、usedScene.abilities。
```

---

### Step 3: 运行时检查与 requestPermissionsFromUser 动态申请

本节针对 **`user_grant`**。`system_grant` 在声明且安装授予后，仍须在每次访问受保护能力前按官方要求鉴权；开放 `system_grant` 通常**不需要** `requestPermissionsFromUser` 弹窗。

#### 官方流程（摘要）

1. 配置文件声明 + 将需要权限的业务对象与权限关联（让用户理解用途）。
2. 用户触发相关功能时调用接口；内部检查是否已授权，未授权则弹窗。
3. 根据授权结果决定是否继续访问。

#### 约束（依据「向用户申请授权」与 AtManager 参考）

- 授权须基于用户可知可控原则；在 UI 中说明申请合理性。
- **用户拒绝授权后，无法再通过 `requestPermissionsFromUser` 拉起授权弹窗**；须引导用户到系统设置手动授权，或调用 `requestPermissionOnSetting`。
- 系统权限弹窗不可被遮挡。
- **每次**执行需要目标权限的操作前，应用须检查是否已具备该权限（可用 `checkAccessToken`）。
- **每次**访问受目标权限保护的接口前，使用 `requestPermissionsFromUser` 请求相应权限（若尚未授予）。
- 用户可能在授权后于设置中撤销权限，**不能**把历史授权状态持久化为永久有效。
- 在 `onWindowStageCreate` 中申请时，须等 `loadContent()` / `setUIContent()` **执行结束**，或在其**回调中**再调用 `requestPermissionsFromUser`；UIExtensionAbility 同理。
- `requestPermissionsFromUser` **仅 Stage 模型**；须传入本应用 UIAbility / UIExtensionAbility 的 `Context`。

#### checkAccessToken（示意）

通过 `abilityAccessCtrl.createAtManager()` 创建 `AtManager`，获取本应用 `accessTokenId` 后调用 `checkAccessToken`，返回 `GrantStatus.PERMISSION_GRANTED` 或 `PERMISSION_DENIED`（完整写法见官方「向用户申请授权」章节）。

```ts
// 示意：官方示例使用 @kit.AbilityKit 的 abilityAccessCtrl、bundleManager、Permissions
// import { abilityAccessCtrl, bundleManager, Permissions } from '@kit.AbilityKit';

async function checkPermissionGrant(permission: Permissions): Promise<abilityAccessCtrl.GrantStatus> {
  const atManager = abilityAccessCtrl.createAtManager();
  let tokenId = 0;
  const bundleInfo = await bundleManager.getBundleInfoForSelf(
    bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_APPLICATION
  );
  tokenId = bundleInfo.appInfo.accessTokenId;
  return atManager.checkAccessToken(tokenId, permission);
}
```

#### requestPermissionsFromUser 与 authResults（示意）

官方示例在 `then` 回调中读取 `data.authResults`（与 `permissions` 数组下标对应）；**当 `authResults[i] === 0` 时表示用户对该权限授权**（见官方向用户申请授权文档中的示例逻辑）。

```ts
// 示意
// import { abilityAccessCtrl, common, Permissions } from '@kit.AbilityKit';

const permissions: Permissions[] = ['ohos.permission.CAMERA'];

function reqPermissionsFromUser(
  permissionList: Array<Permissions>,
  context: common.UIAbilityContext
): void {
  const atManager = abilityAccessCtrl.createAtManager();
  atManager.requestPermissionsFromUser(context, permissionList).then((data) => {
    const grantStatus: number[] = data.authResults;
    for (let i = 0; i < grantStatus.length; i++) {
      if (grantStatus[i] !== 0) {
        // 用户拒绝：不要再次指望 requestPermissionsFromUser 弹窗，走 Step 4
        return;
      }
    }
    // 全部授权：继续访问受保护接口
  });
}
```

API 参考还说明 `PermissionRequestResult` 可包含 `permissions`、`authResults`、`dialogShownResults`、`errorReasons` 等字段；业务侧至少按 `authResults` 判断是否继续。

申请时机建议：在**用户点击**「拍照」「定位」等明确操作后再申请，避免一启动就批量申请敏感权限（官方不鼓励频繁打扰）。

**给 Agent 的提示**：

```markdown
在 [文件/功能] 接入 user_grant 权限 [权限名列表]。UIAbilityContext 获取方式：[说明]。

必须遵守：
- 访问受保护 API 前先 checkAccessToken；未授予再 requestPermissionsFromUser
- Context 为当前 UIAbility / UIExtensionAbility；Stage 模型
- 解析 authResults；0 表示授权（与官方示例一致）
- onWindowStageCreate 中申请须在 loadContent/setUIContent 完成或回调中调用
- 不要把授权结果持久化为永久 true；每次敏感操作前仍要检查
- system_grant 不要误加 requestPermissionsFromUser 作为主路径
- 精确定位 / 模糊定位等组合规则以官方向用户申请授权章节为准

改完后列出：检查点、申请触发 UI、authResults 处理分支。
```

---

### Step 4: 用户拒绝后的二次引导（设置页与 requestPermissionOnSetting）

当 `requestPermissionsFromUser` 返回拒绝，或 `checkAccessToken` 为 `PERMISSION_DENIED` 且系统不再弹窗时：

1. **产品层**：说明该功能需要相应权限；提供按钮引导用户前往  
   **设置 > 隐私与安全 > 权限类型 > 具体应用**（路径见官方「向用户申请授权」）。
2. **接口层**：在满足官方前提时，调用 `requestPermissionOnSetting`（**API version 12+**）拉起权限设置弹窗。

官方与 API 参考约束（摘要）：

- `requestPermissionOnSetting` 适用于用户曾在首次弹窗中**拒绝**、需通过设置页继续申请的场景。
- 调用前应用需先调用过 `requestPermissionsFromUser`；若用户已在首次弹窗授权，再调 `requestPermissionOnSetting` **不会**拉起弹窗。
- 仅支持传入已声明、且用户已撤销的 `user_grant` 权限；列表非空；**同一权限组**；不能包含 `system_grant`。
- 返回 `Promise<Array<GrantStatus>>`，与 `permissionList` 下标对应。

```ts
// 示意：API version 12+
// atManager.requestPermissionOnSetting(context, ['ohos.permission.CAMERA']).then((data) => { ... })
```

依赖系统级开关的能力（相机 / 麦克风 / 定位等全局开关关闭）还涉及 `requestGlobalSwitch`（API version 12+），与「应用权限授予」不同；若遇全局开关关闭，按 API 参考单独处理，不要与 `user_grant` 弹窗混为一谈。

**给 Agent 的提示**：

```markdown
为 [功能] 增加用户拒绝授权后的分支。

必须遵守：
- 拒绝后不要循环 requestPermissionsFromUser 指望弹窗
- 提供简短说明 + 跳转系统设置的能力（文案与入口由产品定）
- 若工程 API ≥ 12 且官方约束满足，可在一键引导中调用 requestPermissionOnSetting
- 调用 requestPermissionOnSetting 前先确认已走过 requestPermissionsFromUser，且权限为用户已撤销的 user_grant
- 二次引导后仍要用 checkAccessToken 或返回的 GrantStatus 确认再访问接口

列出：拒绝 UI、设置引导、是否使用 requestPermissionOnSetting 及前提判断。
```

---

### Step 5: system_grant、manual_settings、受限权限与 ACL 边界

#### system_grant（开放权限）

官方说明：`system_grant` 权限在用户**安装应用时**由系统自动授予（不涉及需弹窗同意的用户个人信息类许可模型）。开放列表中的 `system_grant` 权限申请方式见「声明权限」→ 访问接口。

Agent 不要为所有权限统一写「启动时 requestPermissionsFromUser」。

#### manual_settings（官方概述）

自 **API version 21** 起，官方权限管控概述增加 `manual_settings`：须在包内声明 `reason` / `usedScene`，**不能**通过弹窗请求用户授权，只能由用户在系统设置中授权。与本工作流 Step 2 声明字段要求一致，但**没有** `requestPermissionsFromUser` 主路径；须在 UI 中引导用户去设置开启。

#### 受限开放权限与 ACL（简述）

- 受限开放权限仅少量符合场景的应用可在审批后使用；申请方式见官方「申请使用受限权限（ACL 权限）」。
- 应用权限管控概述说明：**ACL** 允许低 APL 应用在权限定义支持证书授权时跨级申请更高 APL 权限；不当使用会导致上架驳回或撤销授权。
- 具体权限是否受限、是否 `system_grant` / `user_grant`，以权限列表页为准；Agent 不要默认所有 `ohos.permission.*` 都是开放权限。

---

### Step 6: 常见误用（只列官方有依据的）

1. **未在 module.json5 声明就调受保护 API** → 无法获得授权。
2. **`user_grant` 漏 `reason` / `usedScene`** → 上架校验可能被驳回。
3. **把 `system_grant` 当 `user_grant`** → 多余弹窗或错误理解安装期授权。
4. **用户拒绝后反复 `requestPermissionsFromUser`** → 官方写明将无法再次弹窗。
5. **持久化「已授权」状态，不再 `checkAccessToken`** → 用户可能在设置中撤销。
6. **`loadContent` 未完成就在 `onWindowStageCreate` 里申请** → 官方写明可能失败。
7. **多 HAP 对同一权限 `reason` 不一致或场景不全** → 官方 reason 规范列为反例。
8. **受限权限未走 ACL 审批只声明** → 运行时仍无权或上架失败。
9. **遮挡系统权限弹窗** → 违反官方约束。

---

### Step 7: 给编码 Agent 的提示词与验证清单

#### 可复制的上下文约束提示词模板

```markdown
你在鸿蒙（HarmonyOS / ArkTS）工程里实现或修改应用权限申请。先读上下文，再改 module.json5 与业务代码。

## 工程约束
- 工程 API 版本：[填写]
- 目标权限及授权方式：[权限名 → system_grant / user_grant / manual_settings]
- 是否受限开放 / 是否已完成 ACL 审批：[是/否/不适用]
- 声明所在模块：[entry / feature / …]；是否多 HAP：[是/否]
- 申请触发时机：[用户点击某按钮 / 进入某页 / …]

## 必须遵守的规则
1. 以官方权限列表与「选择申请权限的方式」为准，不要套 Android/iOS 权限模型
2. module.json5 requestPermissions：name 必填；user_grant / manual_settings 必须 reason + usedScene
3. user_grant：访问前 checkAccessToken；需要时 requestPermissionsFromUser；按 authResults 分支（0 为授权，与官方示例一致）
4. 用户拒绝后：引导系统设置，或 API 12+ 下按约束使用 requestPermissionOnSetting；不要循环 requestPermissionsFromUser
5. onWindowStageCreate 中申请须在 loadContent/setUIContent 完成之后或回调中
6. system_grant 开放权限：声明后直接访问，不要默认加弹窗申请
7. 受限权限与 ACL 须人工/流程审批，Agent 可整理材料清单但不能代替华为开发者中心审核
8. 不要编造未核对的 API、错误码、版本号或权限开放范围

## 权限与协作边界（表述要准确）
- 模型能力、Agent 能力、默认权限与审批、计费是不同的事，不要混为一谈
- Agent 可以自主核对 module.json5、补全 reason 资源、实现 checkAccessToken / requestPermissionsFromUser、编写拒绝分支与设置引导 UI
- 申请 ACL 受限权限、变更应用 APL / 签名配置、提交开发者中心权限审批等关键操作，须人工确认后再执行；这不等于 Agent 不能先列出所需权限、声明草稿与自检结果，也不等于 Agent 不能自主修改业务侧权限检查代码

## 回传自检表（必须逐条回答）
- [ ] 每个权限的名称与 system_grant / user_grant / manual_settings 结论（依据官方列表）
- [ ] module.json5 声明片段与 string.json reason 键
- [ ] checkAccessToken 与 requestPermissionsFromUser 调用位置、Context 来源
- [ ] authResults 处理与用户拒绝后的二次引导（设置 / requestPermissionOnSetting）
- [ ] 是否遵守 loadContent 后再申请的时机约束
- [ ] 多 HAP reason 是否一致、是否重复声明
- [ ] 列出改动文件与用到的官方 API 名称
- [ ] 哪些步骤已自主完成，哪些 ACL / 审批 / 签名变更待人工确认
- [ ] 建议的真机/模拟器验证：首次允许、首次拒绝、设置中撤销后再进入
```

#### 验证步骤

1. **静态配置**。`module.json5` 语法正确；`user_grant` 的 `reason` 在 `string.json` 存在；`usedScene.when` 为 `inuse` 或 `always`。
2. **编译与安装**。以本工程工具链为准；未声明权限通常会在运行期鉴权失败。
3. **system_grant 路径**。安装后无需弹窗即可访问（若属开放 system_grant）；确认未错误依赖 `requestPermissionsFromUser`。
4. **user_grant 允许路径**。触发功能 → 弹窗允许 → `authResults` 为授权 → 受保护 API 成功。
5. **user_grant 拒绝路径**。拒绝后再次触发：不应反复出现首次授权弹窗；设置引导或 `requestPermissionOnSetting`（API ≥ 12）符合预期。
6. **撤销路径**。在系统设置关闭权限后再次进入功能：应检测到未授权并走申请或引导，而不是使用旧缓存状态。
7. **时机**。若在 `onWindowStageCreate` 申请，确认在 `loadContent` 回调之后调用。

**给 Agent 的提示**：

```markdown
不要声称权限链路已完成。请列出：

- 改了哪些文件（module.json5、string.json、业务 ts/ets）
- 每个权限的授权方式与声明字段是否齐全
- checkAccessToken / requestPermissionsFromUser / requestPermissionOnSetting 的调用点
- 编译是否通过；若未实际编译，明确说明
- 我应在真机/模拟器上做的允许/拒绝/撤销测试步骤与预期
- 是否涉及 ACL / 受限权限待人工审批

不要编造未在官方文档出现的 API、权限名或版本能力。
```

---

## 验收

- [ ] 已根据官方权限列表确认每个目标权限的授权方式（`system_grant` / `user_grant` / `manual_settings`）
- [ ] `module.json5` 的 `requestPermissions` 已逐个声明；`user_grant` / `manual_settings` 含合规 `reason` 与 `usedScene`
- [ ] `system_grant` 开放权限未错误依赖 `requestPermissionsFromUser` 作为主路径
- [ ] `user_grant` 在访问受保护接口前使用 `checkAccessToken`；未授予时使用 `requestPermissionsFromUser`，并处理 `authResults`（与官方示例一致：`0` 为授权）
- [ ] 用户拒绝后未循环依赖 `requestPermissionsFromUser` 弹窗；提供设置引导，或在 API 12+ 且满足约束时使用 `requestPermissionOnSetting`
- [ ] 未将授权状态持久化为永久有效；撤销后再次进入会重新检查
- [ ] `onWindowStageCreate` 申请时机符合 `loadContent` / `setUIContent` 完成后再调用
- [ ] 多 HAP 未重复声明同一权限，或 `reason` 满足官方多包一致性要求
- [ ] 受限开放权限已标注需 ACL / 审批，未假装普通开放权限
- [ ] 与 [Stage 模块化工作流](./stage-modularization-hap-hsp-har.md) 的权限合并说明无冲突
- [ ] 真机或模拟器验证过允许、拒绝、（可选）设置撤销后再次进入
- [ ] 回传区分 Agent 已自主完成项与待人工确认的 ACL / 审批项，没有把「关键操作须人确认」写成 Agent 不能改权限相关代码
- [ ] 文档与代码中没有本次未核对的 API、版本号、权限开放范围或命令

---

## 相关资源

权限模型与路径：

- [应用权限管控概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-permission-mgmt-overview)：`system_grant` / `user_grant` / `manual_settings`、权限组、APL、ACL 概念
- [选择申请权限的方式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/determine-application-mode)：开放与受限权限的操作路径表
- [声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)：`requestPermissions` 字段、`reason` 规范、多 HAP 说明
- [向用户申请授权](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/request-user-authorization)：`checkAccessToken`、`requestPermissionsFromUser`、`authResults`、拒绝后引导、`loadContent` 时机

权限列表：

- [开放权限（系统授权）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all)
- [开放权限（用户授权）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all-user)
- [受限开放权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions)

API 参考：

- [abilityAccessCtrl（AtManager）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-abilityaccessctrl)：`requestPermissionsFromUser`（API version 9+）、`requestPermissionOnSetting`（API version 12+）、`PermissionRequestResult`

交叉：

- [Stage 模型模块化：HAP、HSP 与 HAR](./stage-modularization-hap-hsp-har.md)：多模块权限合并与依赖边界
- [ArkUI 组件导航（Navigation）与系统路由表](./arkui-navigation-routing.md)：Ability / 页面加载与生命周期相关时机