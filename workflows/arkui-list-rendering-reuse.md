# ArkUI 长列表渲染与组件复用：ForEach、LazyForEach、Repeat 与 @Reusable / @ReusableV2 的选用边界

**让编码 Agent 先分清数据量、滚动场景与状态管理版本，再选 ForEach / LazyForEach / Repeat，并按 V1 / V2 边界选用 @Reusable 或 @ReusableV2**

> 作者：Loong (SSLoong) | 日期：2026-12-22

编码 Agent 写鸿蒙长列表时，最容易踩的坑不是「会不会写循环」，而是把三套渲染控制当成同一类「列表 API」：用 `ForEach` 扛上千条业务数据，首屏卡顿、内存飙高；用 `LazyForEach` 却不实现 `IDataSource`、不通过 `DataChangeListener` 通知变更，数据改了界面不跟着变；`keyGenerator` 只返回 index，滑回来以后组件复用错位。还有一类更隐蔽：在状态管理 V1 工程里开 `Repeat` 懒加载，或把 `@ReusableV2` 套在 `@Component` 上；以及以为 `Repeat` 子组件会走 `aboutToReuse` / `aboutToRecycle`，结果生命周期对不上。

本工作流约定：先确认工程 API 版本，以及现有页面用的是状态管理 V1 还是 V2；再按官方边界在 `ForEach`、`LazyForEach`、`Repeat` 之间选型；需要自定义组件复用时，再按 V1 / V2 在 `@Reusable` 与 `@ReusableV2` 之间选型；最后把可复制的上下文约束和验收清单交给编码 Agent。

下文的循环渲染、组件复用、版本标记与约束均来自华为 HarmonyOS / ArkUI 官方文档核对。工程 API 版本未确认时，不要随意使用带版本标记的接口，也不要编造官方没写的复用语义或生命周期。

---

## 目标

- 改动前确认工程 API 版本，并判断列表数据量、是否频繁动态更新、是否需要可视区按需创建
- 按官方边界在 `ForEach`、`LazyForEach`、`Repeat` 之间选型，而不是默认「有数组就用 ForEach」
- 说清官方写明的关键差异：全量渲染 vs 按需创建、`IDataSource` 是否必须、状态变更如何通知、模板复用规则
- `LazyForEach` 保证 `keyGenerator` 唯一且稳定；滚动容器 `cachedCount` 按预加载需要设置，不要只写 index
- `Repeat` 懒加载与状态管理 V2 对齐；遵守「一个滚动容器内一个 Repeat」等官方限制
- 组件复用按 V1 / V2 选型：`@Reusable`（配合 `@Component`）或 `@ReusableV2`（API version 18+，配合 `@ComponentV2`）
- 改动后让 Agent 回传选型结论、关键代码位置与自检表，并在真机 / 模拟器上做快速滑动与内存 / 掉帧核对

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 小数据量、静态或需频繁快速跳转定位的列表（如百条级） | 优先评估 `ForEach`；全量渲染，实现简单 |
| 大数据量、随滚动按需创建与回收的列表 | 用 `LazyForEach`（实现 `IDataSource`）或 `Repeat` 懒加载（API 12+，且配合状态管理 V2） |
| 同一数据源内要按类型渲染多种子组件 | `Repeat` 用 `.template()` + `.templateId()`；相同 template type 才可互相复用 |
| Agent 用 `ForEach` 渲染上千条业务数据，滑动卡顿、内存偏高 | 按本工作流重做循环渲染选型 |
| 列表项自定义组件希望跨屏复用，减少创建销毁开销 | V1 用 `@Reusable`；V2 且 API ≥ 18 用 `@ReusableV2` |
| 迁移到状态管理 V2 后，列表与复用机制需要一起对齐 | 交叉对照 [状态管理工作流](./arkts-state-management-v1-v2.md) 与本工作流 |

不适合本工作流单独解决的情况：状态装饰器本身的选型与混用、列表项里的业务数据持久化、以及布局断点与栅格。那些决定之后，再回到这里处理「这份列表该用哪一种循环渲染 / 组件复用」。状态装饰器见 [状态管理工作流](./arkts-state-management-v1-v2.md)；断点与自适应见 [自适应布局工作流](./arkui-adaptive-layout.md)。

---

## 步骤

### Step 1: 先确认工程 API 版本、状态管理版本与列表诉求

人工先确认这些事实，再让 Agent 改代码：

1. 工程实际使用的 API 版本（`compileSdkVersion` / `compatibleSdkVersion` 等）。下文凡是写了「API version ×」的说明，都以这个版本为准。
2. 涉及页面 / 组件分别用 `@Component`（状态管理 V1）还是 `@ComponentV2`（状态管理 V2）。
3. 这次列表的本质诉求是：
   - **小数据、静态或需快速跳转定位**：全量渲染可接受；
   - **大数据、随滚动按需创建**：必须懒加载；
   - **数据频繁增删改**：需要明确「谁通知框架刷新」；
   - **同列表多种子组件形态**：需要模板分流。
4. 数据量大概多少：百条级、千条级还是更多；是否会在运行期频繁插入 / 删除 / 更新。
5. 现有代码里是否已有 `ForEach`、`LazyForEach`、`Repeat`、`@Reusable`、`@ReusableV2`，避免同一滚动容器里混放多种循环却不说明。

版本起点（以官方文档为准）：

| 能力 | 起始版本 / 约束 |
|------|-----------------|
| `ForEach` | 基础循环渲染；全量创建 |
| `LazyForEach` | 按需创建；需实现 `IDataSource` |
| `Repeat` | **API version 12** 起支持 |
| `Repeat` 懒加载（`.virtualScroll()`） | 不支持与状态管理 V1 配合，需配合 V2（如 `@ComponentV2`） |
| `@Reusable` | 装饰 `@Component`（V1 组件复用） |
| `@ReusableV2` | **API version 18** 起支持（同时支持元服务）；仅装饰 `@ComponentV2` |

**给 Agent 的提示**：

```markdown
先不要改代码。根据已打开的文件和我补充的工程 API 版本，列出：

1. 工程 API 版本（compileSdkVersion / compatibleSdkVersion）
2. 涉及的每个组件，以及它用的是 @Component 还是 @ComponentV2
3. 列表数据量大致范围、是否频繁动态更新、是否需要快速跳转定位
4. 现有代码是否已使用 ForEach / LazyForEach / Repeat / @Reusable / @ReusableV2
5. 滚动容器内是否已混放多种循环渲染

工程 API 版本：[填写]。不确定的地方标出来，不要猜，也不要把 Web 前端 v-for / RecyclerView 心智直接套过来。
```

---

### Step 2: 循环渲染三选一（ForEach / LazyForEach / Repeat）

#### 对比表（依据官方 FAQ 与渲染控制指南）

| 维度 | ForEach | LazyForEach | Repeat |
|------|---------|-------------|---------|
| 定位 | 基于数组的循环渲染，**初始化时全量创建**子组件 | 在滚动容器可视区域内**按需创建**，滑出后销毁回收 | 基于数组类型数据的循环渲染；可配合懒加载与多模板 |
| 起始版本 | 基础能力 | 基础能力 | **API version 12** |
| 数据源约定 | 直接使用数组等可迭代数据 | 开发者实现 `IDataSource`，并通过 `DataChangeListener` **手动通知**数据变更 | 直接监听数组类型状态变量变化，**无需**实现 `IDataSource` |
| 适用数据量 | 小数据量（如百条级）、静态数据 | 大数据量列表 | 可配合 `.virtualScroll()` 做懒加载；小数据也可用非懒加载写法 |
| 适合快速跳转定位 | **适合**（官方 FAQ 写明需要频繁快速跳转定位的列表可考虑 ForEach） | 按需创建，首屏与内存更友好，但不是「全量已创建」模型 | 懒加载模式下按可视区创建 |
| 子组件多种形态 | 在 item 内自行分支 | 在 item 内自行分支 | `.template()` + `.templateId()`；`.each()` 等价于 template type 为空字符串的 `.template()` |
| 与状态管理 | 可与 V1 / V2 按组件版本配合 | 可与 V1 / V2 按组件版本配合 | **懒加载模式不支持与状态管理 V1 配合**，否则渲染异常；需配合 V2 |

#### ForEach：全量渲染，适合小数据与快速定位

官方边界（摘要）：

- 初始化时全量渲染列表项。
- 适合小数据量列表（如百条级）、静态数据、需要频繁快速跳转定位的列表。
- **不适合**大数据量或频繁动态更新的列表：易卡顿、内存占用偏高。

选型规则：数据量可控、更在意实现简单或快速定位 → `ForEach`。不要用它扛「无限滚动」式业务列表。

#### LazyForEach：按需创建，开发者负责数据变更通知

官方边界（摘要）：

- 按滚动容器可视区域按需创建子组件；滑出可视区后销毁回收。
- 开发者必须实现 `IDataSource` 接口，并在数据变化时通过 `DataChangeListener` **手动通知**框架。
- 配合 `keyGenerator`：返回值须**唯一且稳定**。仅用 index 作为 key，容易在增删改后复用错位。
- 滚动容器可设置 `cachedCount`，控制可视区外的预加载区域大小。

选型规则：大数据量、需要按滚动回收内存，且能接受维护 `IDataSource` → `LazyForEach`。

#### Repeat：API 12+，数组直驱；懒加载须配 V2

官方边界（摘要）：

- 从 **API version 12** 开始支持。
- 基于数组类型数据，直接监听状态变量变化，**无需**实现 `IDataSource`。
- 支持渲染模板：`.template()` + `.templateId()`，在同一数据源内渲染多种子组件。
- `.each()` 等价于 template type 为空字符串的 `.template()`。
- **相同 template type 的子组件才可互相复用**。
- `.template()` 需在懒加载模式 `.virtualScroll()` 下使用。

**Repeat 关键限制（官方明文，必须遵守）**：

1. Repeat **懒加载模式不支持与状态管理 V1 配合使用**，否则会导致渲染异常；需配合状态管理 V2（例如 `@ComponentV2`）。
2. 滚动容器组件内**只能包含一个 Repeat**；不建议同时混放 `ListItem` / `ForEach` / `LazyForEach` 或多个 Repeat。
3. Repeat 子组件复用时**不会触发** `aboutToRecycle`、`aboutToReuse` 生命周期。
4. Repeat 依赖数组属性的动态修改；密封（sealed）或冻结（frozen）的数组会导致部分功能失效。

选型规则：工程 API ≥ 12，且页面已是（或可迁到）状态管理 V2，希望少写 `IDataSource`、又要懒加载与多模板 → `Repeat` + `.virtualScroll()`。仍在 V1 工程且短期不迁 V2 → 不要开 Repeat 懒加载，改用 `LazyForEach` 或先对照 [状态管理工作流](./arkts-state-management-v1-v2.md) 评估迁移。

#### 选型规则（可直接写进 Agent 上下文）

1. **百条级、静态、要频繁快速跳转** → `ForEach`。
2. **大数据量、按需创建、可维护 IDataSource** → `LazyForEach`；写好 `keyGenerator` 与 `DataChangeListener`；评估 `cachedCount`。
3. **API ≥ 12，状态管理 V2，希望数组直驱 + 懒加载 / 多模板** → `Repeat` + `.virtualScroll()`（多模板用 `.template()`）。
4. **API ≥ 12 但组件仍是 `@Component`（V1）且需要懒加载** → 不要用 Repeat 懒加载；用 `LazyForEach`，或先迁移相关组件到 V2。
5. **同一滚动容器** → 不要混放多个循环渲染机制；Repeat 场景尤其遵守「一个容器一个 Repeat」。

**给 Agent 的提示**：

```markdown
在 [页面 / 组件路径] 为 [列表说明] 选择循环渲染方案。工程 API 版本：[填写]。组件版本：[V1 @Component / V2 @ComponentV2]。

选型结论先写清楚，再改代码：
- 小数据、静态、快速定位 → ForEach；不要用它扛大数据频繁更新
- 大数据、按需创建、可实现 IDataSource → LazyForEach；keyGenerator 唯一且稳定，不要只用 index；数据变更走 DataChangeListener；评估 cachedCount
- API ≥ 12 且状态管理 V2 → 可评估 Repeat；懒加载用 .virtualScroll()；多模板用 .template() + .templateId()
- Repeat 懒加载禁止配 V1；一个滚动容器内只能有一个 Repeat；不要混放 ListItem / ForEach / LazyForEach / 多个 Repeat
- Repeat 复用不会触发 aboutToReuse / aboutToRecycle；不要写依赖这些回调的逻辑
- 不要对 sealed / frozen 数组指望 Repeat 的全部动态能力

改完后列出：选型理由、用到的官方 API 名称、key / 模板策略，以及与 V1/V2 的对齐说明。
```

---

### Step 3: 组件复用两套机制（@Reusable vs @ReusableV2）

循环渲染解决「创建多少项、何时销毁」；组件复用解决「同类自定义组件节点能否进复用池，少做创建销毁」。两者常一起出现在长列表里，但**不是同一套 API**，也不要和 Repeat 自己的模板复用混为一谈。

#### 对比表

| 维度 | `@Reusable`（V1） | `@ReusableV2`（V2） |
|------|-------------------|---------------------|
| 起始版本 | V1 组件复用机制 | **API version 18** 起（同时支持元服务） |
| 装饰对象 | `@Component` 自定义组件 | **仅** `@ComponentV2` 自定义组件 |
| 使用位置 | V1 自定义组件体系 | 仅作为 V2 自定义组件的子组件使用 |
| 复用回调 | `aboutToReuse(params: Record<string, Object> / ESObject)`，**带入参**；需在回调中手动刷新 `@State` 等状态 | `aboutToReuse()` **无入参**；框架在复用前自动重置状态变量（如 `@Local`、`@Param @Once`）并重算 `@Computed` |
| 回收回调 | `aboutToRecycle()` | `aboutToRecycle()`；回收 / 复用阶段会**递归**调用所有子组件的对应生命周期 |
| 复用组标记 | `.reuseId('groupA')` | `.reuse({ reuseId: () => 'groupA' })` |
| 冻结 | 组件冻结需显式开启 `freezeWhenInactive` | 回收期间自动保持冻结；解除冻结后**不会**触发延后刷新 |
| 嵌套 | 按官方示例与场景使用 | **不建议嵌套滥用** `@ReusableV2` |

#### 与状态管理版本的选型边界

| 工程现状 | 循环渲染倾向 | 组件复用倾向 |
|----------|--------------|--------------|
| V1 工程 / API < 18 | `ForEach` 或 `LazyForEach`；不要开 Repeat 懒加载 | `@Reusable` + `.reuseId`；复用时在 `aboutToReuse(params)` 手动刷新状态 |
| V2 工程 / API 12–17 | 可评估 `Repeat`；复用仍用 V1 的 `@Reusable` **不适用**于 `@ComponentV2` | 若必须复用自定义组件，先查官方是否另有适用写法；**不要**把 `@Reusable` 套在 `@ComponentV2` 上，也**不要**在 API < 18 时使用 `@ReusableV2` |
| V2 工程 / API 18+ | `Repeat` 懒加载或 `LazyForEach` 均可按场景选 | `@ReusableV2` + `.reuse({ reuseId: () => ... })`；信任框架重置状态，不要按 V1 习惯依赖带参 `aboutToReuse` |

迁移时：列表从 V1 迁到 V2，不只是换装饰器；`@Reusable` → `@ReusableV2` 的回调签名、复用组写法、冻结语义都变了。逐步迁移策略见 [状态管理工作流](./arkts-state-management-v1-v2.md)，复用迁移细节以官方「V1 到 V2 组件复用迁移」为准。

#### 常见误用（只列官方有依据的）

1. **Repeat 懒加载配 `@Component`（V1）** → 官方写明会导致渲染异常。
2. **`@ReusableV2` 装饰 `@Component`，或当作任意层级随意嵌套** → 官方限制仅装饰 `@ComponentV2`，且不建议嵌套滥用。
3. **以为 Repeat 子项会走 `aboutToReuse` / `aboutToRecycle`** → 官方写明 Repeat 复用时不触发这些生命周期；需要这些回调时，评估的是 `@Reusable` / `@ReusableV2` 自定义组件复用，不是 Repeat 模板复用。
4. **`LazyForEach` 的 `keyGenerator` 只用 index** → 增删改后复用错位；key 须唯一且稳定。
5. **一个 `List` / 滚动容器里混放 ForEach + LazyForEach + Repeat** → Repeat 场景官方不建议混放；即使非 Repeat，混放也会让「谁负责创建销毁」难以推理。

#### 代码对照示例（示意，完整写法以官方指南为准）

`LazyForEach`：稳定 key + 数据变更通知（结构示意）：

```ts
// keyGenerator 必须唯一且稳定；不要只用 index
// LazyForEach(this.dataSource, (item: ItemModel) => {
//   ListItem() {
//     ItemView({ data: item })
//   }
// }, (item: ItemModel) => item.id)

// 数据变更后通过 DataChangeListener 通知，而不是只改底层数组却不通知
```

`@Reusable`（V1）：复用时手动刷新状态：

```ts
@Reusable
@Component
struct ReusableItemV1 {
  @State title: string = '';

  aboutToReuse(params: Record<string, Object>): void {
    // 带入参：在回调里手动把需要显示的状态刷新到本轮数据
    this.title = params.title as string;
  }

  aboutToRecycle(): void {
    // 回收时按需清理
  }

  build() {
    Text(this.title)
  }
}

// 使用处标记复用组：
// ReusableItemV1({ title: item.title }).reuseId('groupA')
```

`@ReusableV2`（V2，API 18+）：无参复用，框架重置状态：

```ts
@ReusableV2
@ComponentV2
struct ReusableItemV2 {
  @Param title: string = '';

  aboutToReuse(): void {
    // 无入参：框架已在复用前重置 @Local / @Param @Once 等，并重算 @Computed
  }

  aboutToRecycle(): void {
    // 回收 / 复用阶段会递归调用子组件对应生命周期
  }

  build() {
    Text(this.title)
  }
}

// 使用处：
// ReusableItemV2({ title: item.title }).reuse({ reuseId: () => 'groupA' })
```

**给 Agent 的提示**：

```markdown
在 [文件] 为列表项自定义组件实现复用。工程 API 版本：[填写]。父组件版本：[V1 / V2]。

必须遵守：
- V1：@Reusable 装饰 @Component；aboutToReuse(params) 里手动刷新 @State 等；用 .reuseId(...)；冻结需显式 freezeWhenInactive
- V2 且 API ≥ 18：@ReusableV2 装饰 @ComponentV2；aboutToReuse() 无入参；用 .reuse({ reuseId: () => ... })；不要嵌套滥用
- API < 18 不要使用 @ReusableV2
- 不要把 @Reusable 套在 @ComponentV2 上，也不要把 @ReusableV2 套在 @Component 上
- Repeat 的模板复用 ≠ @Reusable / @ReusableV2；Repeat 复用不会触发 aboutToReuse / aboutToRecycle
- 不要编造未在官方文档出现的装饰器参数或生命周期

改完后列出：复用机制选型、复用组写法、生命周期处理方式，以及与循环渲染选型的关系。
```

---

### Step 4: 给编码 Agent 的提示词与验证清单

#### 可复制的上下文约束提示词模板

```markdown
你在鸿蒙（HarmonyOS / ArkTS / ArkUI）工程里实现或修改长列表渲染与组件复用。先读上下文，再改代码。

## 工程约束
- 工程 API 版本：[填写，例如 12 / 18 / …]
- 状态管理版本：[V1 @Component / V2 @ComponentV2 / 混用中]
- 列表数据量：[百条级 / 千条级 / 更多]；是否频繁动态更新：[是 / 否]
- 是否需要快速跳转定位：[是 / 否]
- 循环渲染选型：[ForEach / LazyForEach / Repeat（是否 .virtualScroll）]
- 组件复用选型：[不使用 / @Reusable / @ReusableV2]
- 是否同列表多模板：[否 / 是，templateId 规则：…]

## 必须遵守的规则
1. 不要把 Web v-for、Android RecyclerView 心智直接搬过来；以 HarmonyOS 官方渲染控制与复用文档为准
2. 小数据、静态、快速定位用 ForEach；大数据、频繁动态更新不要默认 ForEach
3. LazyForEach 必须实现 IDataSource，数据变更走 DataChangeListener；keyGenerator 唯一且稳定，禁止只用 index；评估滚动容器 cachedCount
4. Repeat 自 API version 12；懒加载不支持状态管理 V1，须配合 @ComponentV2 等 V2 能力
5. 一个滚动容器内只能有一个 Repeat；不建议混放 ListItem / ForEach / LazyForEach 或多个 Repeat
6. Repeat 子组件复用不触发 aboutToRecycle / aboutToReuse；sealed / frozen 数组会导致 Repeat 部分功能失效
7. @Reusable 仅配合 @Component；复用时 aboutToReuse(params) 手动刷新状态；.reuseId 标记复用组
8. @ReusableV2 自 API version 18，仅配合 @ComponentV2；aboutToReuse() 无入参；.reuse({ reuseId: () => ... })；回收期自动冻结；不建议嵌套滥用
9. 升级 compileSdkVersion / compatibleSdkVersion、全量列表架构重构等关键操作，须先说明影响再执行；这不等于不能改业务代码
10. 不要编造未核对的 API、版本能力、生命周期或命令

## 权限与协作边界（表述要准确）
- 模型能力、Agent 能力、默认权限与审批、计费是不同的事，不要混为一谈
- Agent 可以自主盘点现有 ForEach / LazyForEach / Repeat / @Reusable / @ReusableV2 用法，对照官方边界改代码、修正 keyGenerator、补 DataChangeListener、对齐 V1/V2 复用写法
- 涉及全量列表架构重构（例如整页从 ForEach 迁到 LazyForEach/Repeat）、升级工程 compileSdkVersion / compatibleSdkVersion、大范围 V1→V2 迁移等关键操作，须人工确认后再执行；这不等于 Agent 不能先给出影响范围、迁移步骤与自检结果，也不等于 Agent 不能自主修改列表相关业务代码

## 回传自检表（必须逐条回答）
- [ ] API 版本与状态管理 V1/V2 结论
- [ ] 循环渲染选型（ForEach / LazyForEach / Repeat）及为什么不是另外两种
- [ ] 若 LazyForEach：IDataSource、DataChangeListener、keyGenerator、cachedCount 如何落实
- [ ] 若 Repeat：是否 .virtualScroll；是否配合 V2；是否遵守单容器单 Repeat；模板 type 是否一致才复用
- [ ] 若组件复用：@Reusable 还是 @ReusableV2；复用组写法；aboutToReuse 是否按版本正确处理入参/无参
- [ ] 是否误把 Repeat 模板复用当成 @Reusable 生命周期
- [ ] 列出改动文件与用到的官方 API / 装饰器名称（不要编造）
- [ ] 哪些步骤已自主完成，哪些架构重构 / SDK 升级待人工确认
- [ ] 建议的真机/模拟器滑动与内存/掉帧验证步骤
```

#### 验证步骤

1. **API 与版本核对**。确认工程 API 是否满足 Repeat（12+）、`@ReusableV2`（18+）；不满足则不得使用对应能力。
2. **V1 / V2 边界**。Repeat 懒加载页面是否为 `@ComponentV2`；`@Reusable` / `@ReusableV2` 是否装饰了匹配的组件类型。
3. **key 与数据通知**。`LazyForEach` 增删改后，界面与数据一致，无错位；`keyGenerator` 未退化为纯 index。
4. **容器纯度**。目标滚动容器内未混放多种循环渲染；Repeat 场景仅一个 Repeat。
5. **复用生命周期**。使用 `@Reusable` 时，复用后展示的是本轮数据（`aboutToReuse` 已刷新）；使用 `@ReusableV2` 时，确认未再按「带参手动刷状态」的旧写法硬套；未依赖 Repeat 去触发 `aboutToReuse`。
6. **真机 / 模拟器滑动**。快速上下滑动目标列表，观察是否明显掉帧、是否异常空白或错项；有条件时对比改动前后内存与流畅度。
7. **关键变更**。若本次包含 SDK 升级或整页架构切换，确认已人工同意后再合入。

**给 Agent 的提示**：

```markdown
不要声称长列表改造已经完成。请列出：

- 改了哪些文件
- 最终循环渲染选型（ForEach / LazyForEach / Repeat）及为什么
- 最终组件复用选型（无 / @Reusable / @ReusableV2）及为什么
- keyGenerator / templateId / reuseId（或 reuse.reuseId）如何保证稳定与分组正确
- 与状态管理 V1/V2、API 版本如何对齐
- 编译是否通过；若未实际编译，明确说明
- 我应在真机/模拟器上做哪些滑动与检查（快速滑、跳转、增删改后回滑），预期看到什么
- 哪些架构重构或 SDK 升级需要我人工确认

不要编造未在官方文档出现的 API、版本号、生命周期或命令。
```

---

## 验收

- [ ] 已确认工程 API 版本；`Repeat`（API version 12）、`@ReusableV2`（API version 18）等带版本标记的能力均按该版本理解
- [ ] 已区分小数据全量渲染与大数据按需创建，没有用 `ForEach` 包打天下
- [ ] `LazyForEach` 场景已实现 `IDataSource`，数据变更通过 `DataChangeListener` 通知；`keyGenerator` 唯一且稳定，未仅用 index；`cachedCount` 已按预加载需要评估
- [ ] `Repeat` 场景：API ≥ 12；懒加载已配合状态管理 V2（如 `@ComponentV2`），未与 V1 混用懒加载；滚动容器内仅一个 Repeat，未混放 `ListItem` / `ForEach` / `LazyForEach` / 多个 Repeat
- [ ] `Repeat` 多模板使用 `.template()` + `.templateId()`，且仅相同 template type 互相复用；`.template()` 在 `.virtualScroll()` 下使用
- [ ] 未依赖 `Repeat` 触发 `aboutToReuse` / `aboutToRecycle`；未对 sealed / frozen 数组强依赖 Repeat 动态能力
- [ ] `@Reusable` 仅用于 `@Component`；`aboutToReuse(params)` 中已手动刷新需要的状态；复用组使用 `.reuseId`
- [ ] `@ReusableV2` 仅在 API 18+ 且 `@ComponentV2` 上使用；`aboutToReuse()` 无入参；复用组使用 `.reuse({ reuseId: () => ... })`；未嵌套滥用
- [ ] 与 [状态管理工作流](./arkts-state-management-v1-v2.md) 的 V1 / V2 边界一致：V1 工程不硬上 Repeat 懒加载与 `@ReusableV2`
- [ ] 真机或模拟器上验证过快速滑动、回滑后内容正确；有条件时核对内存与掉帧表现
- [ ] 回传内容区分了 Agent 已自主排查项与待人工确认的架构重构 / SDK 升级，没有把「关键操作须人确认」写成 Agent 不能自主改代码
- [ ] 文档与代码中没有本次未核对的 API、版本号、生命周期或命令

---

## 相关资源

循环渲染：

- [ForEach、LazyForEach、Repeat的区别及适用场景](https://developer.huawei.com/consumer/cn/doc/doccenter-dev-faq/arkui-kit-faq-0002)：官方 FAQ，三选一的适用边界
- [LazyForEach：数据懒加载](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-rendering-control-lazyforeach)：`IDataSource`、`DataChangeListener`、`keyGenerator`、`cachedCount`
- [Repeat：可复用的渲染控制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-rendering-control-repeat)：API 12+、模板、懒加载与官方限制
- [Repeat 参考](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-rendering-control-repeat)：接口与属性参考

组件复用：

- [@ReusableV2装饰器：组件复用](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-new-reusablev2)：API 18+、无参 `aboutToReuse`、`.reuse`、冻结语义
- [从V1迁移到V2的组件复用](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-v1-v2-migration-reusable)：`@Reusable` → `@ReusableV2` 的迁移边界

交叉：

- [ArkTS 状态管理 V1 与 V2 的选用与混用边界](./arkts-state-management-v1-v2.md)：本工作流中 Repeat 懒加载与 `@ReusableV2` 所依赖的 V1 / V2 判断
