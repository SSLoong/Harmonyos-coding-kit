# UIAbility 生命周期与 Want 启动参数：冷启动、热启动、onNewWant 与页面路由的边界

**让编码 Agent 先分清 UIAbility / Want 负责的组件启动与跨 Ability 传参，再按官方生命周期与 launchType 处理冷启动与复用实例，页面栈跳转单独走 Navigation 工作流**

> 作者：Loong (SSLoong) | 日期：2026-12-27

编码 Agent 接鸿蒙「深度链接 / 分享跳转 / 再次打开同一 Ability / 传参打开详情页」需求时，常见的错误不是「会不会写 `onCreate`」，而是把 Android Activity + Intent 或 Web 路由的心智原样搬过来：在 `onNewWant` 里直接 `loadContent` 换整棵 UI 树；把 Want 里的 `parameters` 当成全局路由表，在任意页面用 `router.pushUrl` 解析；冷启动只读 `onNewWant` 却忽略 `onCreate` 才收到的 Want；singleton 模式下重复 `startAbility` 却期待新的 `onWindowStageCreate`；multiton 下误以为会走 `onNewWant`；specified 模式却不实现 `AbilityStage.onAcceptWant`；在 `onBackground` 里做数据库事务等耗时保存；把 `NavPathStack.pushPathByName` 与 `startAbility` 混成同一套「路由 API」；未核对 `launchType` 就在 `onCreate` 里做仅应执行一次的初始化，却在热启动时重复执行。

本工作流约定：先确认工程 API 版本、`module.json5` 里目标 UIAbility 的 `launchType` 与入口 Want 来源；按官方生命周期表把 WindowStage 创建、前后台、销毁与 Want 送达点对齐；区分**冷启动**（实例新建，走 `onCreate`）与**热启动 / 复用实例**（已存在实例再次拉起，走 `onNewWant`，singleton / specified 匹配到已有实例时不走 `onCreate` / `onWindowStageCreate`）；Want 字段只使用 API 参考中列明的含义；应用内页面跳转与参数传递走 [ArkUI 组件导航工作流](./arkui-navigation-routing.md)，不把 `startAbility` 与 `NavPathStack` 混写；最后把可复制的上下文约束和验收清单交给编码 Agent。

下文的回调名称、启动模式、Want 字段与序列均来自华为 HarmonyOS 官方文档核对。工程 API 版本与设备形态未确认时，不要随意使用带版本角标的回调（如 `onWillForeground` 20+），也不要编造错误码、launchType 行为或全设备一致的 onDestroy 触发条件。

---

## 目标

- 改动前确认 API 版本、UIAbility 的 `launchType`（singleton / multiton / specified）以及本次需求属于组件启动传参还是应用内页面导航
- 说清官方边界：UIAbility 生命周期负责**应用组件实例**与 WindowStage；`onCreate` **仅冷启动**触发；实例已存在时再次拉起走 `onNewWant`（launchType 与 specified 的 `onAcceptWant` 匹配规则见官方）
- `onWindowStageCreate` 中 `loadContent`、订阅 `windowStageEvent`；销毁链 `onWindowStageWillDestroy` → `onWindowStageDestroy` → `onDestroy` 各做轻量且职责相符的事
- Want 作为 `startAbility` 等载体：`bundleName` / `abilityName` / `moduleName`、`action` / `entities` / `uri` / `type`、`parameters`、`flags` 等按 API 参考使用；注意 IPC 体积上限与 `parameters` 类型约束
- 冷启动在 `onCreate(want, launchParam)` 解析入参；热启动 / 复用实例在 `onNewWant` 更新数据，通过 `launchWant` / `lastRequestWant` 或应用内状态把参数交给 UI 层，而不是默认再次 `loadContent`
- 应用内子页面跳转、返回、路由表由 **Navigation + NavPathStack** 负责，见导航工作流；跨 Ability 或系统拉起才用 Want + `startAbility`
- 改动后让 Agent 回传生命周期与 Want 处理表、launchType 结论、与导航的边界说明，并在真机验证冷启动、热启动（或任务切回）、前后台与（若需要）specified 多实例

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 桌面图标 / 系统入口首次打开应用 | 冷启动：`onCreate` → `onWindowStageCreate` → `onForeground`；Want 在 `onCreate` |
| 应用进程仍在，从桌面或任务栏再次点开同一 singleton EntryAbility | 热启动 / 复用：`onNewWant` → `onForeground`（无新的 `onCreate` / `onWindowStageCreate`，官方单实例说明） |
| 分享链接、浏览器、其他应用隐式 Want 拉起本 Ability | 解析 `action` / `uri` / `entities`；skills 匹配失败 / 多匹配时的系统行为按 Want 概述 |
| 应用内按钮 `context.startAbility` 打开本应用另一个 UIAbility 并传 `parameters` | 显式 Want；目标 Ability 冷启或 `onNewWant` 取决于目标 `launchType` |
| specified 文档应用：同一路径打开同一实例，新文档新实例 | `launchType: specified` + Want.parameters 中的实例键 + `AbilityStage.onAcceptWant` 返回 Key |
| 从 Want 参数打开「应用内某一页」 | Want 只到 Ability 层：在 `onCreate` / `onNewWant` 把参数写入可观察状态，由已 `loadContent` 的宿主通过 **NavPathStack** 跳子页，见导航工作流 |
| 监听全局 Ability 生命周期 | `ApplicationContext.on('abilityLifecycle')`（官方生命周期指南说明） |
| 任务切前台时不想非预期进 `onNewWant` | 官方 FAQ：`onCreate` 中 `setOnNewWantSkipScenarios` 组合 `contextConstant.Scenarios` 标志位 |

不适合本工作流单独兜住的情况：ExtensionAbility / ServiceExtension 完整生命周期；`startAbilityByCall` 后台 Callee 通信细节；应用接续与 `onWindowStageRestore` 迁移栈；元服务 `ShowMode` 全套 UX。那些以专项指南为准，再回到这里对齐 UIAbility + Want 与页面导航边界。

---

## 步骤

### Step 1: 确认 API 版本、launchType 与需求归属

人工先确认这些事实，再让 Agent 改代码：

1. 工程 **API 版本**（影响 `onWillForeground` 20+、`Want` 100KB/200KB 上限、`setOnNewWantSkipScenarios`、onDestroy 在最近任务一键清理等说明）。
2. 目标 UIAbility 在 `module.json5` 的 **`launchType`**：`singleton`（默认单实例）、`multiton`（每次新建实例）、`specified`（需 `AbilityStage.onAcceptWant`）。`standard` 为 multiton 曾用名。
3. 本次是 **系统 / 其他应用 / 跨 Ability** 拉起，还是 **同一 UIAbility 内** 换页。
4. 入参来源：桌面冷启、`startAbility`、任务切回、深链 URI 等。
5. 是否已有在 `onNewWant` 里 `loadContent` 或混用 `@ohos.router` 的旧代码。

**给 Agent 的提示**：

```markdown
先不要改代码。根据已打开的 EntryAbility / module.json5 和我补充的信息，列出：

1. 工程 API 版本与涉及的 UIAbility 名称、launchType
2. 需求是跨 Ability / 系统 Want 启动，还是应用内 Navigation 页面跳转
3. 冷启动 vs 复用实例时，官方应触发的回调序列（onCreate / onNewWant / onWindowStageCreate）
4. 是否已有 loadContent 调用点、Want 解析位置、NavPathStack 宿主页
5. specified 时是否已有 AbilityStage.onAcceptWant

不确定的回调或版本门槛标出，不要猜 Activity launchMode 或 iOS URL scheme 行为。
```

---

### Step 2: UIAbility 与 WindowStage 生命周期（何时触发、适合做什么）

官方说明：生命周期回调在**应用主线程**执行，宜轻量；耗时任务用异步或子线程，避免阻塞主线程。

#### 核心状态（API 参考摘要）

| 状态 | 含义 | 典型回调 |
|------|------|----------|
| Create | 实例已创建 | `onCreate`（**仅冷启动**） |
| Foreground | 拉到前台、可与用户交互 | `onForeground`；API 20+ 另有 `onWillForeground` / `onDidForeground` |
| Background | UI 完全不可见后 | `onBackground`；API 20+ 另有 `onWillBackground` / `onDidBackground` |
| Destroy | 实例即将销毁 | `onDestroy` |

#### 回调对照（依据「UIAbility 组件生命周期」与 API 参考）

| 回调 | 触发时机（摘要） | 适合做什么 | 不宜做什么 |
|------|------------------|------------|------------|
| `onCreate(want, launchParam)` | 首次创建实例；**仅冷启动** | 整实例只执行一次的初始化；读取首次 Want / `LaunchParam`；可按官方 FAQ 配置 `setOnNewWantSkipScenarios` | 假定每次启动都会进此回调；重量级同步阻塞 |
| `onWindowStageCreate(windowStage)` | 实例创建后、进前台前创建 WindowStage 后 | `loadContent` 加载根页面；`windowStage.on('windowStageEvent', …)` 订阅 SHOWN/ACTIVE/INACTIVE/HIDDEN/RESUMED/PAUSED | 在热启动复用实例时期待再次调用（singleton 复用时不走） |
| `onForeground()` | 切前台且 UI 可见前（API：首次到前台或从后台回前台） | 申请前台需要的资源（如定位） | 替代 Want 解析或页面路由 |
| `onBackground()` | UI 完全不可见后 | 释放 UI 不可见时的资源；官方写明执行时间较短 | 数据库事务、保存用户数据等耗时操作 |
| `onWindowStageWillDestroy(windowStage)` | 实例销毁前，WindowStage **仍可用** | 注销 `windowStageEvent`；释放通过 WindowStage 获取的资源 | 在 WindowStage 已销毁后仍使用它 |
| `onWindowStageDestroy()` | WindowStage 销毁**后** | 释放 UI 资源；**仅 UIAbility 正常退出**时触发，低内存杀进程等异常退出不触发 | 假设所有退出路径都会调用 |
| `onDestroy()` | 实例销毁前最后一个 UIAbility 回调 | 释放系统资源、保存数据；可用 Promise 异步（官方建议避免退出后异步未执行完） | 依赖最近任务一键清理、调试移除任务等**不一定**触发场景（见官方 API 与指南说明） |
| `onNewWant(want, launchParam)` | **已创建的 UIAbility 再次被拉起** | 更新资源与数据供后续 UI 展示；配合 singleton / specified 复用实例 | 默认再次 `loadContent` 导致页面栈与状态错乱 |
| `onWindowStageRestore(windowStage)` | 跨端迁移恢复页面栈时 | 迁移场景；官方写明迁移启动时执行完 `onCreate`/`onNewWant` 后走此回调，**不**执行 `onWindowStageCreate` | 与普通冷启动混用同一套 load 逻辑不区分 |

#### 官方流程摘要（前台启动 vs 后台启动）

- **启动到前台**：`onCreate` → `onWindowStageCreate` → `onForeground`；切到其他应用 → `onBackground`；再切回 → `onNewWant` → `onForeground`。
- **经 `startAbilityByCall` 启动到后台**：`onCreate` → `onBackground`（**不**执行 `onWindowStageCreate`）；再拉到前台 → `onNewWant` → `onWindowStageCreate` → `onForeground`。

**给 Agent 的提示**：

```markdown
在 [EntryAbility.ets] 梳理生命周期与 Want 处理，不改页面路由 API。

必须遵守：
- onCreate 只做冷启动一次的事；Want 首次解析可在此完成
- onWindowStageCreate 中 loadContent 根页面一次（除非官方迁移 restore 等特殊路径）
- onNewWant 只更新参数/状态，由 UI 层 NavPathStack 决定是否 push 子页
- onBackground 不做耗时持久化；onDestroy 注意官方不保证触发的场景
- 需要 WindowStage 事件用 windowStageEvent，与 Ability 前后台回调分工清晰

改完后输出：回调 → 本项目的处理逻辑 对照表。
```

---

### Step 3: 冷启动、热启动与 onNewWant

#### 术语与官方界定

| 概念 | 官方依据 | Agent 应如何处理 Want |
|------|----------|------------------------|
| 冷启动 | `onCreate` 文档：**仅会在 UIAbility 冷启动时触发** | 在 `onCreate(want, launchParam)` 读取 Want；`launchWant` 与此次 want 一致 |
| 实例已存在再次拉起 | 生命周期指南：再次启动已存在实例 → `onNewWant`；API：`已经启动的UIAbility实例再次被拉起` | 在 `onNewWant` 更新；`lastRequestWant` 为最近一次 Want |
| singleton | 实例已存在则复用，**只**进 `onNewWant`，**不**进 `onCreate` / `onWindowStageCreate`；启动中重复 start 可能 **16000082** | 勿在热启动路径重复全量初始化或 loadContent |
| multiton | 每次 `startAbility` **新建**实例，走新的 `onCreate` / `onWindowStageCreate` | 一般不依赖 `onNewWant` 承载「新开一页」语义 |
| specified | `onAcceptWant` 匹配已有实例 → `onNewWant`；否则新建 → `onCreate` + `onWindowStageCreate` | parameters 中放实例键；AbilityStage 返回稳定 Key 字符串 |

#### 向 UI 层传递 Want（推荐边界）

1. Ability 层解析 Want，写入 **AppStorage / 单例状态 / EventEmitter** 等（与状态管理工作流一致），或调用已在 `onWindowStageCreate` 中加载的页面的刷新入口。
2. 若需打开应用内子页面：宿主 `Navigation` 在参数就绪后 `pushPathByName`，路由名与 `parameters` 映射在页面层定义，**不要**在 Ability 里调用 `router.pushUrl`。
3. 使用 `this.launchWant` / `this.lastRequestWant` 做调试与兜底时，理解 API 参考中的取值规则。

**给 Agent 的提示**：

```markdown
为 [深链/分享/二次打开] 实现 Want 处理。launchType：[singleton|multiton|specified]。

必须遵守：
- 冷启动：onCreate 解析 want.parameters / uri
- 热启动：onNewWant 更新同一套状态，不重复 loadContent
- 打开应用内详情：NavPathStack.pushPathByName（见 arkui-navigation-routing.md）
- multiton 不要假设 onNewWant；specified 必须说明 onAcceptWant 的 Key 规则
- API 12+ 三方拉起其他应用优先链接而非显式 Want（Want 概述说明），本应用内仍可用显式 bundleName+abilityName

回传：冷/热路径序列图（文字即可）与参数如何流到 NavDestination。
```

---

### Step 4: Want 字段（仅用 API 参考列明的含义）

Want 用于组件间信息传递；常见用法是作为 `startAbility()` 的参数。

| 字段 | 官方说明（摘要） |
|------|------------------|
| `deviceId` | 被拉起方设备 ID；未设置表示当前设备 |
| `bundleName` | 被拉起方应用包名 |
| `moduleName` | 被拉起方模块名；HAR 内 Ability 时须填**依赖该 HAR 的 HAP/HSP 的 moduleName** |
| `abilityName` | 被拉起方 Ability 名；与 bundleName 同设时可显式匹配 |
| `action` | 隐式 Want 的通用操作（查看、分享等），可配合 uri/parameters |
| `entities` | 隐式 Want 的类别补充，用于过滤 Ability 类型 |
| `uri` | 统一资源标识；可匹配 scheme、authority、path 等 |
| `type` | MIME 类型，如打开文件场景 |
| `parameters` | 键值对；含系统赋值键、wantConstant.Params、应用自定义键；Value 类型受限；超量数据用 WriteRawDataBuffer 或 uri（见约束） |
| `flags` | `wantConstant.Flags`，如临时 URI 读权限 |
| `fds` 15+ | 文件描述符集合；拉起方在 parameters 固定形式传 FD，被拉起方读 `want.fds` |

**约束**：API 22 及之前 Want 传递最大约 **100KB**；API 23 起约 **200KB**（官方 Want 参考）。

**显式 vs 隐式**（Want 概述）：显式指定 `bundleName` + `abilityName`；隐式未指定 `abilityName`，由 skills 匹配，可能失败 / 唯一匹配 / 多选框。

**给 Agent 的提示**：

```markdown
实现从 [调用方] startAbility 到 [目标 Ability] 的 Want 传参。

只使用已核对的 Want 字段；parameters 自定义键 [列出]。
说明 flags / fds 是否使用；parameters 体积是否可能超官方 IPC 上限。
不要编造 parameters 里不存在的系统键含义。
```

---

### Step 5: 与页面内导航（Navigation）的边界

| 维度 | UIAbility + Want | Navigation + NavPathStack（见专用工作流） |
|------|------------------|---------------------------------------------|
| 作用范围 | 应用组件实例启动、销毁、前后台；跨 Ability / 系统拉起 | 同一 UIAbility 窗口内页面栈与子页面 |
| 入口 API | `startAbility(want)`、`UIAbility` 生命周期 | `Navigation`、`pushPath` / `pushPathByName`、`NavDestination` |
| 参数传递 | Want.`parameters` / `uri` 等到 Ability；再交给 UI 状态 | `pushPath` 的 param、`NavDestination.onReady` |
| 返回键 | 系统 Ability / 任务行为 | `NavPathStack.pop`、返回拦截 `setInterception` |
| 配置 | `module.json5` abilities、skills、`launchType` | `routerMap` + `router_map.json` |

**常见误用（只列官方有依据或本仓库已核对边界）**

1. **在 `onNewWant` 里 `loadContent` 换根页面** → 破坏已存在的 Navigation 栈与 WindowStage 状态；应更新参数并由 Navigation 跳页。
2. **用 `startAbility` 打开应用内相邻页面** → 同 Ability 内应 `NavPathStack`，否则多余实例与任务栈。
3. **只在 `onNewWant` 读深链，冷启动永远不读** → 首次启动只进 `onCreate`，不会进 `onNewWant`。
4. **singleton 下期待每次 `startAbility` 都 `onWindowStageCreate`** → 官方单实例复用只 `onNewWant`。
5. **multiton 却实现大量 `onNewWant` 分支** → 新实例应走 `onCreate`。
6. **specified 未实现 `onAcceptWant`** → 无法按 Key 复用实例。
7. **把 `parameters` 当 Navigation 的 `routerMap` name** → 两套机制，需在 Ability 层做显式映射。
8. **混淆 `@ohos.router` 与 Want** → Router 已不推荐；Navigation 工作流为准。
9. **在 `onBackground` 持久化用户数据** → 官方写明时间较短，不适合耗时库事务。
10. **假设 onDestroy 必现** → 一键清理、调试移除任务等官方例外。

#### 权限与协作边界

| 维度 | 准确说法 |
|------|----------|
| Agent 能力 | 可自主起草 EntryAbility 生命周期、Want 解析、状态桥接到 Navigation、module.json5 `launchType` / skills 片段 |
| 须人确认 | 涉及其他应用显式拉起（API 12 起推荐链接方式）、上架 skills 与隐式 Want 合规、真机验证任务栈与深链 |
| 非「Agent 不能执行」 | 改 Ability 代码、路由表、本地编译在宿主允许下可由 Agent 完成；真机 `startAbility` 链验证可能需人工点选系统对话框 |

---

### Step 6: 给编码 Agent 的汇总提示词与验收

```markdown
## 任务
为 [模块/Ability] 实现 Want [场景描述]。工程 API 版本：[填写]。

## 必须遵守
1. launchType：[singleton|multiton|specified]；specified 写出 onAcceptWant Key 规则
2. 冷启动 onCreate 读 Want；热启动 onNewWant 更新；不重复 loadContent
3. 应用内页面只用 Navigation（arkui-navigation-routing.md），不用 router.pushUrl 处理 Want 落页
4. Want 字段仅使用官方 API 参考列出的含义；注意 parameters 大小与类型限制
5. 生命周期回调保持轻量；onBackground 不做耗时 IO
6. 不要编造未核对的 API、错误码、launchType 行为或全设备 onDestroy 语义

## 回传自检表（必须逐条回答）
- [ ] launchType 与冷/热启动预期回调序列
- [ ] Want 字段与 parameters 键列表
- [ ] Ability → UI 状态 → NavPathStack 的传参路径
- [ ] 与 Navigation 工作流的分工说明
- [ ] 是否使用 setOnNewWantSkipScenarios（若适用）
- [ ] 改动文件与官方文档章节依据
- [ ] 建议的真机验证：冷启、复用拉起、前后台、返回栈

## 权限与协作边界
- Agent 可自主改 Ability 与导航桥接代码
- 跨应用隐式 Want、skills 合规与商店策略须人工确认
```

#### 验证步骤

1. **冷启动**。杀进程后从桌面或 `hdc shell aa start` 带 Want 启动 → 断点确认 `onCreate` 收到 want，`onWindowStageCreate` → `loadContent` 一次。
2. **热启动（singleton）**。应用仍在后台或前台实例存在时再次 `startAbility` 同一 Ability → 应 `onNewWant` + `onForeground`，无第二次 `onCreate`。
3. **multiton**。连续两次启动 → 两个任务/两个 `onCreate`（以官方多实例为准）。
4. **specified**。相同 instanceKey → `onNewWant`；新 Key → 新 `onCreate`。
5. **页面**。深链目标页通过 Navigation 抵达，返回键先 pop 子页而非误关 Ability。
6. **前后台**。`onForeground` / `onBackground` 与资源申请/释放一致；不在 `onBackground` 做长事务。

**给 Agent 的提示**：

```markdown
不要声称「已真机验证热启动」除非实际执行。列出改动文件、官方文档章节、未验项与建议验证步骤。
```

---

## 验收

- [ ] 已确认 API 版本与 `launchType`；版本相关回调（20+ 前后台细分、Want 大小限制、onDestroy 例外）按该版本理解
- [ ] 冷启动在 `onCreate` 处理 Want；复用实例在 `onNewWant` 处理；未在热启动路径重复 `loadContent` 或整实例初始化
- [ ] `onWindowStageCreate` 负责 `loadContent` 与 windowStage 订阅；销毁链路与官方说明一致
- [ ] Want 字段与 `parameters` 符合 API 参考；未编造系统键或超 IPC 限制传大数据
- [ ] 应用内页面跳转使用 Navigation / NavPathStack，与 Want 启动边界清晰
- [ ] singleton / multiton / specified 行为与官方启动模式文档一致
- [ ] 与 [ArkUI 组件导航工作流](./arkui-navigation-routing.md)、[Stage 模块化工作流](./stage-modularization-hap-hsp-har.md)（HAR 的 moduleName）无冲突表述
- [ ] 真机或模拟器验证过至少一条冷启动与一条复用/热启动路径（未执行须说明）
- [ ] 文档与代码中没有本次未核对的 API、生命周期名、错误码或设备范围

---

## 相关资源

官方指南与 API（以华为开发者文档为准）：

- [UIAbility 组件生命周期](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/uiability-lifecycle)：前后台流程、`onNewWant` 与 WindowStage 关系、`setOnNewWantSkipScenarios` FAQ
- [UIAbility 组件启动模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/uiability-launch-type)：singleton / multiton / specified、`onAcceptWant`、错误码 16000082
- [Want 概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/want-overview)：显式/隐式 Want、skills 匹配三种情况、API 12 拉起三方建议
- [@ohos.app.ability.UIAbility](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-uiability)：`onCreate` 冷启动、`launchWant` / `lastRequestWant`、`onWindowStageRestore` 等
- [@ohos.app.ability.Want](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-want)：字段说明、parameters 约束、IPC 大小限制

交叉：

- [ArkUI 组件导航（Navigation）与系统路由表](./arkui-navigation-routing.md)：应用内页面栈与 Want 启动边界
- [Stage 模型模块化：HAP、HSP 与 HAR](./stage-modularization-hap-hsp-har.md)：HAR 内 Ability 的 `moduleName` 与 `startAbility`