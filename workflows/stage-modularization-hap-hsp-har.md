# Stage 模型模块化：HAP、HSP 与 HAR 的选型与依赖边界

**让编码 Agent 先定模块职责与分发形态，再选 HAP / HSP / HAR，并守住依赖、资源与多包一致性边界**

> 作者：Loong (SSLoong) | 日期：2026-12-20

编码 Agent 写鸿蒙模块化时，最容易踩的坑不是「会不会建模块」，而是把 npm / Gradle / CocoaPods 的静态库心智原样套到 HAR / HSP 上：多个 HAP / HSP 重复引入同一 HAR，导致代码与资源多份拷贝、包体积膨胀；在 HAR 里引用 `AppScope` 资源，或在 HAR 配置文件里声明 `pages`；在 HSP 里用相对路径（如 `Image("../../resources/base/media/example.png")`）误读调用方 `entry` 的资源；写出循环依赖，或把「B 依赖 C」当成「A 可直接用 C」的依赖传递；误把「HAR 依赖了 HSP」的包当成可外发 SDK；忽略多 HAP / HSP 调试签名一致性校验；以及没核对工程 API 版本就把旧文档的能力限制一刀切（例如断言 HAR / HSP 完全不能声明 UIAbility / ExtensionAbility）。

本工作流约定：先确认工程 API 版本与目标包形态（安装单元 / 编译态复用 / 运行时共享 / 是否外发）；再按官方边界在 HAP、HAR、HSP 之间选型；依赖图显式、无环、无隐式传递；资源与路由按包类型走正确路径；多包场景核对签名与一致性校验；最后把可复制的上下文约束和验收清单交给编码 Agent。

下文的包类型、能力边界、版本分界与约束均来自华为 HarmonyOS 官方文档核对。工程 API 版本未确认时，不要随意断言「HAR / HSP 能不能声明 UIAbility / ExtensionAbility」。

---

## 目标

- 改动前确认工程 API 版本，以及这次诉求是安装 / 运行单元、编译态复用，还是运行时共享与控体积
- 按官方对比在 HAP（entry / feature）、HAR、HSP（应用内 / 集成态）之间选型，而不是默认照搬 npm 静态库心智
- 依赖图显式声明：无循环依赖、无依赖传递幻想；HAR 依赖 HSP 后不得当外发 SDK
- 资源访问按包类型约束：HAR 不引用 `AppScope`；HSP 包内用 `$r`，禁止相对路径误读调用方资源
- 配置文件能力按 API 版本核对：`pages`、UIAbility、ExtensionAbility 各自能写在哪一类包里
- 多 HAP / HSP 场景遵守安装更新一致性校验，调试阶段所有包签名证书一致
- 改动后让 Agent 回传选型结论、依赖方向、导出入口与自检表，并在构建产物与真机 / 模拟器上核对

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 新应用或新模块要拆包：入口、按需功能、共享逻辑 | 先定职责与分发形态，再选 HAP / HAR / HSP |
| 多 feature HAP 之间要共享代码与资源，又担心包体积膨胀 | 优先评估应用内 HSP（运行时一份），而不是每个 HAP 各引一份 HAR |
| 要把公共能力做成二方 / 三方库发布到 OHPM | 用 HAR（或集成态 HSP 的发布路径）；若 HAR 已依赖 HSP，不能外发 |
| Agent 生成了循环依赖，或 A 直接 import 了只被 B 依赖的 C | 按「无环、无传递」重画依赖，显式声明或经 B 封装转发 |
| HAR 里写了 `pages`、引用了 `AppScope`，或 HSP 里用相对路径读图 | 按本工作流校正配置与资源访问 |
| 多 HAP / HSP 联调安装失败、签名不一致 | 核对调试证书一致与官方一致性校验要求 |
| 工程已升到 API 14+ / 18+，旧结论说「HAR/HSP 不能声明 Ability」 | 先核对工程 API 版本，再按版本分界理解能力，不要一刀切 |

不适合本工作流单独解决的情况：业务模块划分的产品策略本身、具体混淆规则细节、以及 Navigation 路由表字段写法（跨包页面解耦可配合 [组件导航工作流](./arkui-navigation-routing.md)）。那些决定之后，再回到这里处理包类型与依赖边界。

---

## 步骤

### Step 1: 先确认工程 API 版本、模块职责与分发形态

人工先确认这些事实，再让 Agent 改工程结构：

1. 工程实际使用的 API 版本。下文凡是写了「从 API × 起」的说明，都以这个版本为准。
2. 这次诉求本质是：
   - **安装与运行单元**：需要可安装的 entry / feature → HAP；
   - **编译态复用**：源码 / 字节码编进宿主，可应用内共享或 OHPM 发布 → HAR；
   - **运行时共享 / 控体积**：同进程只留一份代码与资源，可按需加载 → HSP。
3. 是否需要对外发布（二方私仓 / 三方中心仓），还是仅本应用内共享。
4. 是否已有多 HAP / 多 HSP；调试签名证书是否统一。
5. 现有 `oh-package.json5` / 模块依赖方向：谁依赖谁、有没有环、有没有「以为能传递」的隐式用法。

**给 Agent 的提示**：

```markdown
先不要改工程结构。根据已打开的文件和我补充的工程 API 版本，列出：

1. 工程 API 版本
2. 本次目标是安装单元（HAP）、编译态复用（HAR）、还是运行时共享（HSP）
3. 是否需要外发到 OHPM（二方/三方），还是仅应用内共享
4. 现有模块列表（entry / feature / har / hsp）与依赖方向
5. 是否已有多 HAP / 多 HSP；签名与安装方式是否已知

工程 API 版本：[填写]。不确定的地方标出来，不要猜，也不要把 npm/Gradle 静态库心智直接套到 HAR/HSP 上。
```

---

### Step 2: HAP / HAR / HSP 选型对比与决策

#### 对比表（依据官方应用包结构 / HAP / HAR / 应用内 HSP 文档）

| 维度 | HAP（entry / feature） | HAR（Static Library） | HSP（Shared Library） |
|------|------------------------|------------------------|------------------------|
| 定位 | 应用安装与运行的基本单元 | 编译态静态共享包；直接编入宿主，不可独立安装运行 | 运行时动态共享包；独立编译；同进程中代码与资源只保留一份 |
| 典型用途 | 入口与按需功能模块 | 应用内复用；也可作二方 / 三方库发布 | 多 HAP / HSP 共享代码与资源以控体积；支持运行时按需加载 |
| 对外导出 | **不支持**对外导出接口和 ArkUI 组件 | 经 `Index.ets` 导出（可在 `oh-package.json5` 的 `main` 自定义） | 经包入口（如 `index.ets`）导出共享能力 |
| 多包引用同一份 | 安装单元按模块安装 | **多包同时引用会造成代码与资源重复拷贝、增大包体积** | 同进程只保留一份，利于控体积 |
| 发布形态 | 随 APP 安装 / 更新 | 应用内共享；或 OHPM 私仓（二方）/ 中心仓（三方） | **应用内 HSP**：编译时与 `bundleName` 强耦合，仅限本应用；**集成态 HSP**：发布到 OHPM 私仓时不耦合 `bundleName`，集成时工具链替换宿主 `bundleName` 并重签名，最终仍成为宿主的应用内 HSP |
| 使用前提 | Stage 模型工程中的模块 | 编译期编入宿主；构建发布建议开启混淆；运行时身份为宿主应用 | HSP 及其使用方均为 **API 10+ Stage 模型**且**启用模块化编译模式**；若 HSP 未开启混淆，后续被集成使用时不会再对其混淆 |
| 权限合并 | — | HAP 引用 HAR 时，编译期**自动合并**权限配置，无需在 HAP 侧重复申请 HAR 已声明的权限 | 按官方模块配置与宿主集成规则处理 |
| 运行时版本区分 | 自身为宿主安装单元 | 按宿主版本区分逻辑时，可用 `getBundleInfoForSelf` 获取 `targetVersion` | 跟随宿主 APP：同进程、同包名、同生命周期 |

HAP 补充边界：

- 仅 UIAbility 且无需 ExtensionAbility 时，**优先单 HAP**（推荐一个 UIAbility + 多页面）。
- 复杂场景需要 ExtensionAbility，或需要按需安装时，用**多 HAP**（entry + feature）。
- 同一设备类型最多 **1 个 entry HAP**（也可不含），**0 或多个 feature HAP**。
- 多 HAP / HSP 安装更新存在**一致性校验**；**调试阶段所有 HAP / HSP 的签名证书必须一致**。

#### 选型规则（可直接写进 Agent 上下文）

1. **需要安装 / 启动 / 按需功能模块** → **HAP**（简单优先单 entry；需要 ExtensionAbility 或按需安装再拆 feature）。
2. **只想编译期复用，且可能外发 SDK** → **HAR**；注意多宿主包同时引用会多份拷贝。
3. **多 HAP / 多模块要共享同一份代码与资源、控体积、可按需加载** → **HSP**（应用内或集成态，按是否外发到私仓选择）。
4. **HAR 一旦依赖了 HSP** → 该 HAR **只能应用内共享**，不能发布到二方 / 三方 OHPM 仓（否则编译失败）。
5. **不要**假设依赖会传递；**不要**在未核 API 版本时断言 Ability 声明能力。

**给 Agent 的提示**：

```markdown
在 [工程 / 模块] 做模块化拆分。工程 API 版本：[填写]。

选型结论先写清楚，再改结构：
- 安装与运行单元 → HAP（优先单 entry；需要 ExtensionAbility / 按需安装再 feature）
- 编译态复用、可外发 → HAR；说明是否会被多个 HAP/HSP 同时引用（体积风险）
- 运行时共享、控体积、按需加载 → HSP；区分应用内 HSP 与集成态 HSP
- HAR 若依赖 HSP，明确标注「不可 OHPM 外发」
- 不要照搬 npm/Gradle 的传递依赖与「一份静态库随便链」假设

改完后列出：每个模块的包类型、依赖方向、是否外发、以及体积/签名相关风险。
```

---

### Step 3: 版本能力边界、依赖红线与资源规范

#### 版本与能力边界（必须先核对工程 API 版本）

| 能力 | HAP | HAR | HSP |
|------|-----|-----|-----|
| 配置文件声明 `pages` | 支持 | **不支持**（避免相对路径冲突）；HAR 可包含页面，通过 `Navigation` 跳转 | 支持 |
| 配置文件声明 UIAbility | 支持 | **从 API 14 起支持** | **从 API 14 起支持**；**不支持入口能力**（`entity.system.home` / `ohos.want.action.home`）；API 13 及以前不支持 |
| 配置文件声明 ExtensionAbility | 支持（按业务） | **从 API 18 起支持**；不支持入口能力；API 17 及以前不支持 | **从 API 18 起支持**；不支持入口能力；API 17 及以前不支持 |

拉起 HAR 中 UIAbility 时：`startAbility` 的 `moduleName` **须填依赖该 HAR 的 HAP / HSP 的 `moduleName`**，不要填成 HAR 自己的臆造模块名。

#### 依赖红线

1. **HAR 与 HSP 均不支持循环依赖**。
2. **HAR 与 HSP 均不支持依赖传递**：A 依赖 B、B 依赖 C 时，A **不能**直接使用 C 的接口 / 组件；必须在 A 中**显式声明**对 C 的依赖，或经由 B **封装转发**。
3. **HAR 可以依赖 HSP**，但依赖了 HSP 的 HAR **只能应用内共享**，发布到二方 / 三方 OHPM 会**编译失败**。

#### 资源与导出规范

**HAR**：

- **不支持**引用 `AppScope` 目录中的资源（编译时不会打包进 HAR，引用会失败）。
- 对外导出统一走 `Index.ets`（可用 `oh-package.json5` 的 `main` 自定义入口）。
- 构建发布建议开启混淆。

**HSP**：

- 包内组件必须用 `$r('app.media.xxx')` 等方式访问**本包**资源。
- **禁止**相对路径访问资源（例如 `Image("../../resources/base/media/example.png")`），否则实际读到的是调用方（如 `entry`）的资源。
- 跨包共享资源：推荐封装 `ResManager` 一类 API，在 `index.ets` 统一导出，避免调用方感知内部资源名。

#### 反例（Agent 高频踩坑）

```ts
// 反例 1：HSP / HAR 包内用相对路径读图 → 实际可能读到 entry 的资源
Image("../../resources/base/media/example.png")

// 正例：包内资源用 $r
Image($r('app.media.example'))

// 反例 2：以为依赖会传递
// A 依赖 B，B 依赖 C → A 直接 import C 的组件  // 不支持，须显式依赖或经 B 转发

// 反例 3：HAR 引用 AppScope 资源 → 编译进 HAR 时不存在，引用失败
// $r('app.media.xxx') 若资源只在 AppScope，HAR 侧会踩坑

// 反例 4：把「依赖了 HSP 的 HAR」发布到 OHPM 二方/三方仓 → 编译失败
```

**给 Agent 的提示**：

```markdown
在 [模块] 调整依赖、资源与配置。工程 API 版本：[填写]。

必须遵守：
- 无循环依赖；无依赖传递幻想；需要 C 就显式声明或经 B 封装
- HAR 不声明 pages；页面经 Navigation 接入（如需要）
- UIAbility / ExtensionAbility 是否可在 HAR/HSP 声明，严格按 API 14 / 18 分界，不要用过期一刀切结论
- startAbility 拉起 HAR 内 UIAbility 时，moduleName 填依赖方 HAP/HSP 的 moduleName
- HAR 不引用 AppScope 资源；导出走 Index.ets / main
- HSP 包内只用 $r 访问本包资源；禁止相对路径；跨包资源经 ResManager 等导出
- HAR 依赖了 HSP 则标注不可外发 OHPM
- 不要编造未在官方文档出现的包能力或版本号

改完后列出：依赖图、配置文件变更、资源访问方式、以及 API 版本相关结论。
```

---

### Step 4: 给编码 Agent 的提示词与验证清单

#### 可复制的上下文约束提示词模板

```markdown
你在鸿蒙（HarmonyOS / ArkTS）Stage 模型工程里做模块化拆分或改依赖。先读上下文，再改工程。

## 工程约束
- 工程 API 版本：[填写，例如 12 / 14 / 18 / …]
- 目标包形态：[单 entry HAP / entry+feature HAP / 应用内 HAR / 可外发 HAR / 应用内 HSP / 集成态 HSP]
- 模块依赖方向约束：[列出允许的 A→B；禁止的环与传递假设]
- 导出入口：[HAR/HSP 的 Index.ets 或 oh-package.json5 main]
- 资源访问规范：HAR 禁止 AppScope；HSP 包内只用 $r，禁止相对路径；跨包资源经统一导出
- 签名与多包：调试阶段所有 HAP/HSP 证书必须一致；安装更新有一致性校验

## 必须遵守的规则
1. 不要把 npm / Gradle / CocoaPods 的静态库与传递依赖心智搬进 HAR/HSP
2. 先定模块职责与分发形态，再选 HAP / HAR / HSP
3. 多包引用同一 HAR 会重复拷贝、增大体积；要运行时一份优先 HSP
4. HAR/HSP 无循环依赖、无依赖传递；需要则显式声明或封装转发
5. HAR 依赖 HSP 后只能应用内共享，不能发 OHPM 二方/三方仓
6. HAR 不在配置文件声明 pages；可含页面经 Navigation 跳转
7. UIAbility：API 14+ 起 HAR/HSP 可声明；HSP 无入口能力；API 13- HSP 不支持；startAbility 的 moduleName 用依赖方 HAP/HSP
8. ExtensionAbility：API 18+ 起 HAR/HSP 可声明且无入口能力；API 17- 不支持
9. HSP 使用方与 HSP 本身均为 API 10+ Stage 且模块化编译；未混淆的 HSP 被集成后不会再被混淆
10. 不要编造未核对的 API、版本能力或命令

## 权限与协作边界（表述要准确）
- 模型能力、Agent 自主排查、仓库/签名等权限审批是三件不同的事，不要混为一谈
- Agent 可以自主排查依赖图、配置、资源路径、构建报错与文档边界
- 关键配置变更（如调试签名证书更换、新增模块/包名相关工程配置、发布到 OHPM 的凭据与仓地址等）需要人工确认后再落库或执行；这不等于 Agent 不能先给出变更说明与风险清单

## 回传自检表（必须逐条回答）
- [ ] API 版本与选型理由（HAP / HAR / HSP，是否外发）
- [ ] 依赖图：无环；无隐式传递；HAR→HSP 时已标注不可外发
- [ ] pages / UIAbility / ExtensionAbility 声明是否落在允许的包类型与 API 版本
- [ ] HAR 未引用 AppScope；导出入口正确
- [ ] HSP 资源均为 $r 本包访问或经统一导出；无相对路径读资源
- [ ] 多 HAP/HSP 签名一致性是否已说明
- [ ] 列出改动文件、oh-package.json5 依赖变更、构建产物类型（.hap/.har/.hsp）
- [ ] 哪些步骤已自主完成，哪些关键配置待人工确认
```

#### 验证步骤

1. **依赖图检查**。核对各模块 `oh-package.json5`（及工程模块依赖）：无环；凡使用到的包均有显式依赖；不存在「只写了 B→C 却让 A 直接用 C」。
2. **构建产物**。对涉及模块执行 `Build > Make Module` 或工程所用 hvigor 构建，确认产物类型与预期一致（`.hap` / `.har` / `.hsp`）。
3. **资源与路由**。HAR：确认无 `AppScope` 引用、无配置文件 `pages`；HSP：包内 `$r`、无相对路径误读；跨包页面优先系统路由表 / Navigation，而不是错误的相对资源路径。
4. **Ability 声明（若涉及）**。按 API 14 / 18 分界检查 `module.json5`；`startAbility` 的 `moduleName` 指向依赖方 HAP / HSP。
5. **多包签名与安装**。调试证书一致；真机或模拟器上安装验证（例如 `hdc install entry.hap feature.hap`，按实际产物文件名调整）。
6. **外发路径（若有）**。确认待发布 HAR 未依赖 HSP；HSP 混淆策略符合「未开启则集成后不再混淆」的预期。

**给 Agent 的提示**：

```markdown
不要声称模块化改造已经完成。请列出：

- 改了哪些文件与模块
- 每个模块最终包类型（HAP entry/feature、HAR、应用内 HSP、集成态 HSP）及选型理由
- 依赖图（方向列表）；确认无环、无隐式传递；HAR→HSP 是否存在及外发结论
- pages / UIAbility / ExtensionAbility 的配置落点与所依据的 API 版本
- 资源访问方式（$r / ResManager / 禁止的相对路径是否已清除）
- 构建是否通过、产物有哪些；若未实际构建，明确说明
- 多 HAP/HSP 签名是否一致；我应如何用 hdc 或 IDE 安装验证
- 哪些关键配置变更需要我人工确认（签名、新增模块、OHPM 发布等）

不要编造未在官方文档出现的 API、版本号、包能力或命令。
```

---

## 验收

- [ ] 已确认工程 API 版本；UIAbility（API 14+）、ExtensionAbility（API 18+）、HSP 使用前提（API 10+ Stage + 模块化编译）等均按该版本理解，没有用过期一刀切结论
- [ ] 已按职责与分发形态选型：HAP / HAR / HSP（含应用内 vs 集成态）理由清楚
- [ ] 单 Ability 简单应用优先单 HAP；多 HAP 时 entry / feature 数量符合「同设备类型最多 1 个 entry、0+ feature」
- [ ] 依赖图无环；无依赖传递幻想；需要的包均显式声明或经中间模块封装转发
- [ ] HAR 依赖 HSP 时仅应用内共享，未当作可外发 OHPM SDK
- [ ] HAR 未在配置文件声明 `pages`；未引用 `AppScope` 资源；导出经 `Index.ets` / `main`
- [ ] HSP 包内资源使用 `$r` 等本包方式；无相对路径误读调用方资源；跨包资源有统一导出（如 `ResManager`）
- [ ] 多 HAP / HSP 调试签名证书一致；安装 / 更新路径考虑过一致性校验
- [ ] 构建产物类型与预期一致（`.hap` / `.har` / `.hsp`）
- [ ] 真机或模拟器上验证过安装与基本拉起（含多 HAP 场景如需要）
- [ ] 回传内容区分了 Agent 已自主排查项与待人工确认的关键配置，没有混淆模型能力、Agent 能力与权限审批
- [ ] 文档与代码中没有本次未核对的 API、版本号或命令

---

## 相关资源

应用包与模块化：

- [应用程序包概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-package-overview)：Stage 模型应用包结构与 HAP / HAR / HSP 定位
- [HAP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hap-package)：entry / feature、多 HAP 约束与一致性校验
- [HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)：静态共享包、资源与发布、依赖 HSP 的限制
- [应用内 HSP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)：动态共享包、应用内与集成态、资源与按需加载
