# HarmonyOS 自动化测试与验收：Local Test、Instrument Test、Mock 与 UITest 的分层选型与边界

**让编码 Agent 先认清 Local / Instrument / Mock / UITest 的分层边界与运行环境限制，再选型、隔离依赖、编写可执行用例，并把命令行与 CI 验收落到可核对的官方事实上**

> 作者：Loong (SSLoong) | 日期：2026-12-25

编码 Agent 接鸿蒙「补测试 / 做验收」需求时，最容易踩的坑不是「会不会写 `describe` / `it`」，而是把 Android 单元测试 / Instrumentation / Espresso 心智原样搬过来：纯逻辑却塞进 `ohosTest` 拖设备；依赖系统 API 却硬塞 Local Test 又不 Mock；手动建了用例文件却忘记注册到 `List.test.ets`；UITest 导入混用 `@ohos.UiTest` 与 `@kit.TestKit`；以及在 Linux CI 或 Linux 云端沙箱里假设 `hvigorw test` 一定能跑通。

本工作流约定：先确认工程 API 版本与 Stage 模型，并判断诉求属于「主机侧纯逻辑」「需设备/系统 API / UIAbility」「系统或外部依赖隔离」还是「UI 控件交互」；再按官方边界在 Local Test、Instrument Test、Mock、UITest 之间选型；手动新增用例必须注册进 `testsuite()`；命令行与覆盖率路径以官方为准，并显式区分 macOS/Windows 与 Linux、真机签名与 `hdc` 使能等运行环境边界；最后把可复制的上下文约束和验收清单交给编码 Agent。

下文的目录约定、Mock 版本门槛、CLI 参数、报告路径与平台限制均来自华为 HarmonyOS 官方「代码测试」「Local Test」「仪器测试（Instrument Test）」「Mock能力」「UITest User Guide」核对。工程 API 版本未确认时，不要随意使用仅 API 11+ 的 Mock，也不要编造官方没写的参数、导入路径或「全平台可跑」承诺。

---

## 目标

- 改动前确认工程 API 版本与是否为 Stage 模型，并判断诉求属于：主机侧纯逻辑、需设备/系统 API/UIAbility、依赖隔离，还是 UI 控件交互
- 说清分层边界：Local Test 在 `test`、不需设备、不支持测系统 API / C/C++；Instrument Test 在 `ohosTest`、需真机或模拟器、可测系统 API 与 UI
- Mock：仅 API 11+ Stage；系统/外部模块用 `import mock` + `src/mock/` + `mock-config.json5`；本地模块可用 `@ohos/hamock` / `@ohos/hypium` 或 `import mock`
- UITest：基于 Hypium，用例在 `ohosTest/ets/test`；从 `@kit.TestKit` 导入（与工程 SDK 对齐）；走 `abilityDelegator` → `Driver` → `ON` → `expect`；首次设备需使能 `persist.ace.testmode.enabled`
- CLI：Local 用 `hvigorw test`（官方标注不支持 Linux）；Instrument 用 `hvigorw onDeviceTest`；覆盖率不支持开启混淆；多 module/scope 逗号分隔；手动用例须注册 `List.test.ets`
- 改动后让 Agent 回传选型结论、Mock 映射、用例注册点、命令与报告路径、自检表，并标明哪些需人工确认设备/签名/`hdc`/`hvigorw` 审批

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 纯 ArkTS 业务逻辑、工具函数、可 Mock 隔离后的领域代码 | Local Test（`test`）；不需设备；勿测系统 API / C/C++ |
| 需调用系统 API、验证 UIAbility 生命周期或 UI 交互 | Instrument Test（`ohosTest`）；需真机或模拟器，编译签名 HAP |
| Local / Instrument 中要隔离系统模块、外部依赖或本地模块 | Mock；API 11+ Stage；按系统/外部 vs 本地模块选 `import mock` 或 hamock/hypium |
| 控件查找、点击、输入、断言等 UI 自动化 | UITest（Hypium + `@kit.TestKit` 的 `Driver` / `ON`）；用例在 `ohosTest/ets/test` |
| 手动新建了 `*.test.ets` 但套件不跑 | 检查是否已注册进 `List.test.ets` 的 `testsuite()` |
| 要在 CI 里跑 Local Test 覆盖率 | 先核对平台：官方明确 `hvigorw test` **不支持 Linux**；勿假设 Linux 沙箱可直接跑通 |
| Agent 把「需人工确认 `hdc` / 签名 / 安装」写成「Agent 不能执行」 | 纠正表述：区分模型能力、Agent 能力、宿主默认权限与审批、计费；见 Step 6 |

不适合本工作流单独兜住的情况：业务算法正确性本身、性能测试压测方案、第三方测试云厂商接入细节、以及混淆开启后的覆盖率绕过。那些决定之后，再回到这里处理测哪一层、如何 Mock、如何验收。

---

## 步骤

### Step 1: 先确认工程 API 版本、模型与测试诉求

人工先确认这些事实，再让 Agent 改测试目录或代码：

1. 工程实际使用的 API 版本。Mock 仅 **API 11 及以上**的 Stage 模型工程支持；未达版本不要硬上 `import mock`。
2. 是否为 **Stage 模型**。Local Test 官方说明仅支持 Stage；Instrument / UITest 也按 Stage 工程常见布局理解。
3. 这次诉求本质是：
   - **主机侧纯逻辑**（无系统 API、可 Mock 隔离）→ Local Test；
   - **需设备、系统 API、UIAbility 生命周期或 UI** → Instrument Test（UI 控件交互进一步落到 UITest）；
   - **依赖不可控 / 系统模块挡路** → 先定 Mock 策略，再选 Local 或 Instrument。
4. 用例目录现状：`test`（Local）与 `ohosTest`（Instrument / UITest）是否已有 Hypium 脚手架、`List.test.ets`。
5. 运行与验收环境：开发机是 macOS / Windows 还是 Linux；是否有已连接真机或模拟器、签名与 `hdc`；CI 是否 Linux（影响 Local Test CLI）。
6. 是否开启混淆：官方共同限制——**覆盖率测试不支持开启混淆**。

#### 分层选型对照（摘要）

| 类型 | 用例目录 | 是否需设备 | 语言 / 模型 | 能力边界 |
|------|----------|------------|-------------|----------|
| Local Test | `test` | 否 | ArkTS；仅 Stage | 不支持测 C/C++ 方法及系统 API；遇系统 API 须 Mock |
| Instrument Test | `ohosTest` | 是（真机或模拟器；签名 HAP） | ArkTS / JS | 可测系统 API、UIAbility 生命周期与 UI 交互 |
| Mock | `src/mock/` + `mock-config.json5` 等 | 随宿主测试层 | API 11+ Stage | Instrument 与 Local 均支持模块 Mock |
| UITest | `ohosTest/ets/test` | 是；首次需使能 testmode | Hypium + TestKit | `Driver` / `ON` 控件匹配与交互断言 |

**给 Agent 的提示**：

```markdown
先不要改代码。根据已打开的文件和我补充的工程信息，列出：

1. 工程 API 版本；是否 Stage 模型
2. 测试诉求：主机侧纯逻辑 / 需系统 API 或 UIAbility / UI 控件交互 / 依赖隔离
3. 现有 test 与 ohosTest 目录、List.test.ets、mock-config.json5 现状
4. 开发机与 CI 操作系统（尤其是否 Linux）；是否已有设备、签名、hdc
5. 是否开启混淆（覆盖率场景）

工程 API 版本：[填写]。不确定的地方标出来，不要猜，也不要把 Android 单元测试目录或 Espresso 写法直接搬进来。
```

---

### Step 2: Local Test（主机侧，无设备）

适用：不依赖系统 API、可在主机侧快速反馈的 ArkTS 逻辑；或已通过 Mock 隔离系统/外部依赖后的代码。

#### 边界（依据「Local Test」「代码测试」）

- 用例放在 **`test`** 目录。
- **不需要**运行在设备或模拟器上。
- 支持 **ArkTS**；**仅支持 Stage 模型**。
- **不支持**测试 C/C++ 方法及**系统 API**；遇到系统 API 必须做 Mock 隔离。
- 手动创建测试文件后，必须将用例类注册到 `List.test.ets` 的 `testsuite()` 中，否则不会执行。
- 覆盖率：**不支持开启混淆**（与 Instrument 共同限制）。

#### CLI（依据「Local Test」）

```bash
hvigorw test -p module={moduleName} -p coverage={true|false} -p scope={suiteName}#{methodName} -p patch={patchPath}
```

- 默认生成覆盖率报告（`coverage=true`）：
  - HTML（`index.html`）与 JSON（`coverageReport.json`）在 `/.test/default/outputs/test/reports`
  - 结果文件在 `/.test/default/intermediates/test/coverage_data/test_result.txt`
- **平台限制**：官方明确标注 `hvigorw test` **不支持在 Linux 上执行**。Linux CI 或 Linux 云端沙箱**不能**假设可直接跑通 Local Test。
- `patch` 为可选增量覆盖率参数：仅支持**绝对路径**，后缀必须为 `.patch` 或 `.diff`（可通过 `git diff` 生成）。

**给 Agent 的提示**：

```markdown
在模块 [moduleName] 为 [纯逻辑场景] 补充 Local Test。工程 API 版本：[填写]；Stage：[是/否]。

必须遵守：
- 用例放在 test 目录；使用 Hypium 的 describe / it / expect 等既有风格
- 禁止直接测系统 API 或 C/C++；依赖系统能力时先 Mock（见 Step 4）
- 新建用例类必须注册到 List.test.ets 的 testsuite()
- 不要假设 Linux CI 能跑 hvigorw test；平台限制要写进验收说明
- 覆盖率场景不要开启混淆；patch 仅绝对路径且后缀 .patch/.diff
- 不要编造未核对的 CLI 参数、报告路径或「全平台可跑」结论

改完后列出：用例文件路径、List.test.ets 注册点、建议的 hvigorw test 命令、报告与结果文件路径、运行环境前提。
```

---

### Step 3: Instrument Test（真机 / 模拟器）

适用：需要系统 API、UIAbility 生命周期或 UI 交互的仪器测试；编译带签名信息的 HAP 安装运行。

#### 边界（依据「仪器测试（Instrument Test）」「代码测试」）

- 用例放在 **`ohosTest`** 目录。
- **需要**运行在真机或模拟器上。
- 支持 **ArkTS / JS**。
- 可测系统 API、UIAbility 生命周期与 UI 交互。
- 手动创建测试文件后，同样必须注册到 `List.test.ets` 的 `testsuite()`。
- 覆盖率：**不支持开启混淆**。

#### CLI（依据「仪器测试（Instrument Test）」）

```bash
hvigorw onDeviceTest -p module={moduleName} -p coverage={true|false} -p scope={suiteName}#{methodName} -p ohos-debug-asan={true|false} -p patch={patchPath} -p device={SN}
```

- 报告路径：`/.test/default/outputs/ohosTest/reports`
- 结果文件：`/.test/default/intermediates/ohosTest/coverage_data/test_result.txt`
- ASan 日志：`/.test/default/intermediates/ohosTest/coverage_data`
- 命令行执行时**不支持配置 product，默认为 default**。
- 多个 `module` / `scope` 用逗号隔开。
- 多设备时用 `hdc list targets` 获取 SN，再传 `-p device={SN}`。
- `patch` 规则同 Local：绝对路径，后缀 `.patch` 或 `.diff`。

**给 Agent 的提示**：

```markdown
在模块 [moduleName] 为 [系统 API / UIAbility / UI] 补充 Instrument Test。工程 API 版本：[填写]。

必须遵守：
- 用例放在 ohosTest；需签名 HAP 与真机/模拟器，不要写成「无设备可跑」
- 新建用例必须注册 List.test.ets 的 testsuite()
- 命令用 hvigorw onDeviceTest；多设备传 device=SN（hdc list targets）
- 覆盖率勿开混淆；product 命令行不可配，默认 default
- 不要编造未核对的 asan/patch/scope 语义或报告路径

改完后列出：用例路径、注册点、onDeviceTest 命令草稿、报告路径、设备与签名前提（哪些需人工确认审批后再执行）。
```

---

### Step 4: Mock 能力边界

适用：Local 或 Instrument 中需要隔离系统模块 API、外部依赖或本地模块，使用例可稳定执行。

#### 版本与范围（依据「Mock能力」）

- 仅 **API 11 及以上版本的 Stage 模型工程**支持。
- **Instrument Test 与 Local Test 均支持**模块 Mock。

#### 系统模块 API / 外部依赖模块：`import mock`

1. 在 `src/mock/` 下编写 Mock 实现文件。
2. 在 `src/mock/mock-config.json5` 中定义目标模块名到 `source`（相对模块根目录路径）的映射。
3. 运行时 `import` 目标模块将指向 Mock 实现代码。

#### 本地模块

- 可使用 `@ohos/hamock` / `@ohos/hypium` 插件包的 mock 接口，或使用 `import mock`。

#### 配置示意（字段名以官方为准；勿编造未核对键）

```json5
{
  // 示意：目标模块名 -> { source: 相对模块根目录的 Mock 实现路径 }
  // "示例模块名": {
  //   "source": "src/mock/示例Mock实现.ets"
  // }
}
```

**给 Agent 的提示**：

```markdown
为 [被测代码] 隔离 [系统模块/外部依赖/本地模块]。工程 API 版本：[填写]（须 ≥ 11 且 Stage）。

必须遵守：
- API < 11 或非 Stage：不要引入 import mock；改选型或升级前提需人工确认
- 系统/外部依赖：src/mock/ 实现 + mock-config.json5 的 source 映射
- 本地模块：可用 @ohos/hamock / @ohos/hypium 的 mock，或 import mock
- Local 侧遇系统 API 必须 Mock，禁止假装「直接测系统 API」
- 不要编造未核对的 mock-config 字段或运行时钩子名

改完后列出：Mock 文件路径、mock-config 映射条目、被测 import 如何落到 Mock、建议在 Local 还是 Instrument 下验证。
```

---

### Step 5: UITest 自动化测试

适用：在设备上对控件进行匹配、点击、输入与断言的 UI 自动化；基于单元测试框架 Hypium 运行。

#### 边界（依据「UITest User Guide」）

- 基于 `@ohos/hypium` 的 `describe` / `it` / `expect` / `Level` 等。
- 用例放在 **`ohosTest/ets/test`**。
- Kit 体系下从 **`@kit.TestKit`** 导入 `abilityDelegatorRegistry`、`Driver`、`ON`。
  - 旧文档常见 `@ohos.UiTest`；迁移或新写代码须与工程 SDK 版本对齐，**勿混用未核对导入**。
- 核心流程：
  1. `abilityDelegatorRegistry.getAbilityDelegator()` 与 `getArguments().bundleName` 构造 `Want` 并 `startAbility`；
  2. `Driver.create()` 初始化驱动；
  3. `ON` 做控件匹配与交互；
  4. `expect(...).assertEqual(...)` 断言。
- 首次在 HarmonyOS 设备上运行 UITest，需先执行：

```bash
hdc -n shell param set persist.ace.testmode.enabled 1
```

使能 UITest 测试能力。

#### 流程示意（接口名以官方为准；勿编造未核对参数）

```ts
import { describe, it, expect, Level } from '@ohos/hypium';
import { abilityDelegatorRegistry, Driver, ON } from '@kit.TestKit';
// Want / startAbility 等按工程 SDK 与官方 UITest 示例对齐；勿混用未核对的 @ohos.UiTest 导入

export default function exampleUiTest() {
  describe('ExampleUiTest', () => {
    it('shouldInteractWithControl', Level.LEVEL0, async (done: Function) => {
      const delegator = abilityDelegatorRegistry.getAbilityDelegator();
      const bundleName = abilityDelegatorRegistry.getArguments().bundleName;
      // 构造 Want 并 startAbility（字段以官方示例与工程 Ability 名为准）
      // await delegator.startAbility(want);

      const driver = Driver.create();
      // await driver.delayMs(...); 若官方示例有等待，按示例使用，勿臆造未核对 API
      // const component = await driver.findComponent(ON.id('...'));
      // await component.click();
      // expect(...).assertEqual(...);
      done();
    });
  });
}
```

**给 Agent 的提示**：

```markdown
为 [页面/控件流程] 补充 UITest。工程 API 版本与 SDK：[填写]。

必须遵守：
- 用例在 ohosTest/ets/test；Hypium describe/it/expect/Level
- 从 @kit.TestKit 导入 abilityDelegatorRegistry、Driver、ON；不要与 @ohos.UiTest 混用，除非工程 SDK 文档明确且已人工核对
- 流程：delegator + bundleName 构造 Want → startAbility → Driver.create → ON 匹配交互 → expect 断言
- 首次设备需 hdc 使能 persist.ace.testmode.enabled 1；把该步骤写入验收，不要省略
- 新建套件注册 List.test.ets
- 不要编造未核对的 Driver/ON API 重载或隐式等待参数

改完后列出：导入来源、启动 Ability 方式、控件匹配策略、断言点、testmode 使能命令、onDeviceTest 命令草稿。
```

---

### Step 6: 常见误用与 Agent / 权限表述边界

#### 常见误用（只列官方有依据的）

1. **纯逻辑却默认上 Instrument** → 无系统 API / UI 诉求时应优先 Local，反馈更快且不绑设备。
2. **Local Test 直接测系统 API 或 C/C++** → 官方不支持；须 Mock 隔离或改 Instrument。
3. **手动新建用例未注册 `List.test.ets`** → `testsuite()` 未收录则不会执行。
4. **API < 11 或非 Stage 却上 Mock** → Mock 仅 API 11+ Stage。
5. **UITest 混用 `@ohos.UiTest` 与 `@kit.TestKit`** → 须与工程 SDK 对齐，勿混用未核对导入。
6. **设备未使能 UITest testmode** → 首次需 `hdc -n shell param set persist.ace.testmode.enabled 1`。
7. **Linux CI 假设 `hvigorw test` 可跑** → 官方明确 Local Test CLI 不支持 Linux。
8. **开启混淆还做覆盖率** → 覆盖率测试不支持开启混淆。
9. **命令行配置 product** → 通过 CLI 执行测试不支持配置 product，默认为 default。
10. **多设备未传 SN** → 用 `hdc list targets` 取 SN，`-p device={SN}`。
11. **`patch` 用相对路径或错误后缀** → 须绝对路径，后缀 `.patch` 或 `.diff`。

#### 模型能力 / Agent 能力 / 权限与审批 / 计费（表述要准确）

必须区分四个维度，禁止混为一谈：

| 维度 | 含义 | 本工作流中的准确说法 |
|------|------|----------------------|
| 模型能力 | 模型是否「知道」如何写 Hypium / Mock / UITest | 以官方核对事实为边界生成用例与配置；不编造 API |
| Agent 能力 | Agent 是否「能」改仓库、起草命令、整理报告路径 | Agent 可以自主：选型、补 `test`/`ohosTest`、Mock 配置、注册 `List.test.ets`、写自检表与命令草稿 |
| 默认权限与审批 | 宿主是否默认允许执行安装签名 HAP、`hdc`、`hvigorw` 等 | 在真机安装签名 HAP、执行 `hdc` 或 `hvigorw` **可能需要人工确认**——这是**运行环境与宿主默认权限/审批配置**边界，**不等于**「Agent 不能自主执行」 |
| 计费 | 云端设备、额度、第三方测试服务等 | 本仓库不展开具体计费；涉及付费云真机时标「待人工确认」，勿写成能力缺失 |

**错误表述示例**：「Agent 不能执行 `hvigorw onDeviceTest` / 不能装 HAP」。  
**正确表述示例**：「命令与用例已就绪；在已连接设备且签名可用的 macOS/Windows 环境执行 `hvigorw onDeviceTest`；若宿主对 `hdc`/`hvigorw`/安装签名 HAP 开启了审批，需人工确认后再跑。Linux 环境不要假设 Local Test CLI 可跑通。」

---

### Step 7: 给编码 Agent 的提示词与验证清单

#### 可复制的上下文约束提示词模板

```markdown
你在鸿蒙（HarmonyOS / ArkTS）工程里实现或修改自动化测试。先读上下文，再改 test / ohosTest / mock，不要先假设能在当前沙箱跑通全部 CLI。

## 工程约束
- 工程 API 版本：[填写]；Stage 模型：[是/否]
- 测试诉求：[纯逻辑 / 系统 API·UIAbility / UI 控件 / 依赖隔离]
- 选型结论：[Local / Instrument / Mock / UITest（可组合）]，理由：[一句话]
- 运行环境：[macOS / Windows / Linux]；CI 是否 Linux：[是/否]
- 设备与签名现状：[无 / 模拟器 / 真机 SN / 签名是否就绪]
- 混淆：[开/关]（覆盖率场景必须关混淆）

## 必须遵守的规则
1. 以官方「代码测试 / Local Test / Instrument Test / Mock能力 / UITest User Guide」为准；不要套 Android 测试目录心智
2. Local：test 目录；无设备；ArkTS + Stage；禁止测系统 API/C/C++，须 Mock
3. Instrument：ohosTest；需真机/模拟器与签名 HAP；可测系统 API / UIAbility / UI
4. 手动用例必须注册 List.test.ets 的 testsuite()
5. Mock：仅 API 11+ Stage；系统/外部用 import mock + src/mock + mock-config.json5；本地可用 hamock/hypium mock 或 import mock
6. UITest：ohosTest/ets/test；@kit.TestKit 的 abilityDelegatorRegistry / Driver / ON；与 SDK 对齐勿混用 @ohos.UiTest；首次设备使能 persist.ace.testmode.enabled
7. CLI：Local → hvigorw test（不支持 Linux）；Instrument → hvigorw onDeviceTest；覆盖率路径按官方；product 默认 default；patch 绝对路径 .patch/.diff
8. 不要编造未核对的 API、导入路径、CLI 参数、报告路径或平台能力

## 权限与协作边界（表述要准确）
- 区分：模型能力 / Agent 能力 / 默认权限与审批 / 计费
- Agent 可以自主：分层选型、补用例与 Mock、注册 List.test.ets、起草命令与自检表、标明 Linux 不能跑 Local CLI 等环境前提
- 在真机安装签名 HAP、执行 hdc 或 hvigorw 若触发宿主审批，须人工确认——这是权限/审批与运行环境边界，禁止写成「Agent 不能自主执行」

## 回传自检表（必须逐条回答）
- [ ] API 版本、Stage、选型理由（为何不是其他层）
- [ ] Local / Instrument 目录与 List.test.ets 注册是否完成
- [ ] 若涉系统 API：Mock 方案（import mock 映射或改 Instrument）是否落地
- [ ] 若涉 UITest：导入来源、startAbility、Driver/ON、testmode 使能命令
- [ ] 覆盖率与混淆：是否确认未开混淆；报告/结果路径是否按官方写出
- [ ] CLI 命令草稿（module/scope/device/coverage/patch）；Linux 限制是否已声明
- [ ] 列出改动文件与用到的官方 API / 命令名称
- [ ] 哪些已自主完成；哪些设备连接、签名、hdc/hvigorw 审批待人工确认
- [ ] 建议的验证步骤与预期（含负面：未注册不执行、Linux 不跑 Local 等）
```

#### 验证步骤

1. **静态结构**。用例在正确目录（`test` vs `ohosTest` / `ohosTest/ets/test`）；`List.test.ets` 已注册；Mock 时 `mock-config.json5` 映射存在且 `source` 为相对模块根路径。
2. **导入与 SDK 对齐**。UITest 确认 `@kit.TestKit`（或经人工核对的等价导入），无混用未核对模块名。
3. **Local 路径（非 Linux）**。在 macOS/Windows 执行 `hvigorw test -p module=...`；查看 `/.test/default/outputs/test/reports` 与 `test_result.txt`。Linux 环境记录「按官方不支持」即可，不要伪装跑通。
4. **Instrument / UITest 路径**。设备已连接；UITest 首次已 `persist.ace.testmode.enabled 1`；`hvigorw onDeviceTest ...`；查看 `/.test/default/outputs/ohosTest/reports` 与对应 `test_result.txt`。
5. **多设备 / 范围**。`hdc list targets` → `-p device={SN}`；`scope=suite#method`；多 module/scope 逗号分隔。
6. **覆盖率**。确认未开混淆；需要时核对 HTML/JSON 报告；增量 `patch` 仅绝对路径且后缀合法。
7. **负面用例**。未注册 `testsuite` 的用例不执行；Local 直接碰系统 API 应改为 Mock 或 Instrument；Linux 上不假设 Local CLI 成功。

**给 Agent 的提示**：

```markdown
不要声称「全部测试已在当前环境跑绿」除非真实执行过。请列出：

- 改了哪些文件（test / ohosTest / mock / List.test.ets）
- 选型与 API 版本相关前提（尤其 Mock ≥ 11 Stage）
- 建议的 hvigorw test / onDeviceTest 命令与报告路径
- 哪些步骤因 Linux / 无设备 / 签名 / 宿主审批未实际执行
- 我应在本机或 CI 上做的验证步骤与预期
- 回传中是否准确区分了模型能力、Agent 能力、权限审批与计费

不要编造未在官方文档出现的 API、CLI 参数、报告路径或「Linux 可跑 Local Test」结论。
```

---

## 验收

- [ ] 已确认工程 API 版本与 Stage；Mock 仅在 API 11+ Stage 使用
- [ ] 已按诉求在 Local / Instrument / Mock / UITest 间选型，没有把系统 API 塞进未 Mock 的 Local Test
- [ ] Local：用例在 `test`；理解无设备、不支持系统 API/C/C++；`List.test.ets` 已注册
- [ ] Instrument：用例在 `ohosTest`；理解需真机/模拟器与签名 HAP；CLI 为 `hvigorw onDeviceTest`；报告路径按官方
- [ ] Mock：系统/外部走 `import mock` + `src/mock/` + `mock-config.json5`；本地可用 hamock/hypium 或 `import mock`
- [ ] UITest：`ohosTest/ets/test`；`@kit.TestKit` 导入与 SDK 对齐；`Driver`/`ON`/断言流程完整；首次设备已规划 `persist.ace.testmode.enabled`
- [ ] 覆盖率场景未开启混淆；`patch` 规则（绝对路径、`.patch`/`.diff`）已说明
- [ ] 已声明 `hvigorw test` **不支持 Linux**；未在 Linux CI/沙箱假装 Local 已跑通
- [ ] 回传区分 Agent 已自主完成项与待人工确认的设备 / 签名 / `hdc` / `hvigorw` 审批项；未把审批边界误写成「Agent 不能执行」
- [ ] 编译或测试命令以实际执行结果为准（未执行须明确说明原因）
- [ ] 文档与代码中没有本次未核对的 API、版本号、CLI 参数、报告路径或平台能力

---

## 相关资源

官方指南（以华为开发者文档为准）：

- [代码测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/code-test)：Local / Instrument 总览与共同限制（如覆盖率与混淆）
- [Local Test](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/local-test)：`test` 目录、无设备、Stage、系统 API 限制、`hvigorw test` 与 Linux 平台限制、报告路径
- [仪器测试（Instrument Test）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/instrumentation-test)：`ohosTest`、设备与签名 HAP、`hvigorw onDeviceTest`、报告与 ASan 路径
- [Mock能力](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mock)：API 11+ Stage、`import mock`、`mock-config.json5`、本地模块 mock
- [UITest User Guide](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/uitest-guidelines)：Hypium 目录、`@kit.TestKit`、`Driver`/`ON`、testmode 使能

交叉：

- [Stage 模型模块化：HAP、HSP 与 HAR](./stage-modularization-hap-hsp-har.md)：模块边界影响 `module=` 传参与测试工程结构
- [ArkTS 多线程并发：TaskPool、Worker 与 @Sendable](./arkts-concurrency-taskpool-worker.md)：并发代码的可测性与 `@Sendable` 约束；测试分层仍以本工作流为准
