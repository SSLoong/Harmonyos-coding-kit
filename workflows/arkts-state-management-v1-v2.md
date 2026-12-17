# ArkTS 状态管理 V1 与 V2 的选用与混用边界

**让编码 Agent 先认清组件属于哪一版状态管理，再选装饰器**

> 作者：Loong (SSLoong) | 日期：2026-12-17

ArkTS 状态管理分 V1、V2 两个版本，两版各有一套装饰器。编码 Agent 改状态相关代码时，常见的错误不是语法，而是版本串台：在 `@Component` 组件里写 `@Local`、`@Param`，在 `@ComponentV2` 组件里写 `@State`，或者把 V1 的 `@Link` 双向同步原样搬进 V2。还有一类更隐蔽：迁移过程中 V1 组件和 V2 组件互相传复杂对象，编译能过，但一边改了另一边不刷新。

本工作流约定：先确认工程的 API 版本和现有组件用的是哪一版，再决定新代码跟随哪一版；对照官方能力对照表选装饰器，并注意两版能力并不完全相同的地方；涉及 V1、V2 互相传数据时，按官方混用规则处理；最后按清单核对编译和 UI 刷新。

下文的装饰器、限制条件和版本标记均来自华为 HarmonyOS / ArkUI 官方文档。工程 API 版本未确认时，不要使用带版本标记的接口。

---

## 目标

- 改动前判断每个涉及的组件是 `@Component`（V1）还是 `@ComponentV2`（V2）
- 按官方建议决定新代码用 V1 还是 V2，而不是由 Agent 随意切换
- 按官方「V1 与 V2 能力对照」选装饰器，并写出两版能力的差异
- V1 与 V2 之间传复杂类型数据时，按官方混用规则处理，避免双重代理
- 改动后让 Agent 列出用到的装饰器及其所属版本
- 编译通过后，在预览器、模拟器或真机上核对交互后的 UI 刷新

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 新页面或新组件需要声明状态 | 先定版本，再选组件内状态、外部输入、输出的装饰器 |
| Agent 生成的代码编译报错，提示装饰器不能用在某个组件里 | 多半是 V1、V2 装饰器放错了组件 |
| 已有 V1 工程要逐步迁移到 V2 | 分组件迁移，过渡期会出现混用 |
| V1 父组件要复用一个 V2 子组件，或反过来 | 复杂类型数据的传递要按混用规则处理 |
| 修改嵌套对象或数组元素后 UI 不刷新 | 先分清当前是 V1 还是 V2 的观察能力，再决定怎么改 |

不适合本工作流单独解决的情况：页面布局、路由设计和数据持久化方案本身。那些决定之后，再回到这里处理组件状态。

---

## 步骤

### Step 1: 先确认工程和组件的版本

人工先确认这些事实，再让 Agent 改代码：

1. 工程实际使用的 API 版本。下文写了「API version ×」的装饰器和接口，都以这个版本为准。
2. 涉及的组件分别用 `@Component` 还是 `@ComponentV2`。
3. 这是新开发的应用，还是已经大量使用 V1 的应用。
4. 这次改动是否要跨 V1、V2 组件传数据。

官方的使用指引：

- 对于新开发的应用，建议直接采用 V2 版本进行开发。
- 对于已使用 V1 的应用，如果 V1 的功能和性能满足需求，无需立即切换至 V2。
- 现阶段需要混用 V1 和 V2 的，参阅官方「状态管理V1和V2混用场景」。官方说明编译器、工具链和 DevEco Studio 会对某些误用和混用场景进行校验。

版本起点（以官方文档为准）：

| 装饰器或接口 | 起始版本 |
|--------------|----------|
| `@ComponentV2` | API version 12 |
| `@Local`、`@Param`、`@Once`、`@Event`（在 `@ComponentV2` 组件中使用） | API version 12 |
| `@ObservedV2`、`@Trace` | API version 12 |
| `UIUtils.enableV2Compatibility`、`UIUtils.makeV1Observed` | API version 19 |

同一个 struct 不能同时用 `@ComponentV2` 和 `@Component` 装饰。`@ComponentV2` 组件中只能使用 V2 的状态变量装饰器，包括 `@Local`、`@Param`、`@Once`、`@Event`、`@Provider`、`@Consumer` 等；`@ComponentV2` 组件暂不支持 `LocalStorage` 等现有自定义组件的能力。

**给 Agent 的提示**：

```markdown
先不要改代码。根据已打开的文件和我补充的工程 API 版本，列出：

1. 涉及的每个组件，以及它用的是 @Component 还是 @ComponentV2
2. 这些组件里已有的状态装饰器，以及各自属于 V1 还是 V2
3. 这次改动是否会在 V1 组件和 V2 组件之间传数据，传的是基本类型还是对象、数组
4. 你打算沿用的版本，以及理由

工程 API 版本：[填写]。不确定的地方标出来，不要猜。
```

---

### Step 2: 按能力对照表选装饰器

官方迁移概述给出了 V1 与 V2 的能力对照。下面摘出组件状态最常用的几项：

| V1 | V2 | 官方说明的差异 |
|----|----|----------------|
| `@Component` | `@ComponentV2` | `@Component` 搭配 V1 状态变量；`@ComponentV2` 搭配 V2 状态变量 |
| `@State` | 无外部初始化：`@Local`；外部初始化一次：`@Param`、`@Once` | `@State` 和 `@Local` 都是数据源。区别是 `@State` 可以从外部传入初始化，`@Local` 无法从外部初始化 |
| `@Prop` | `@Param` | 都是自定义组件参数。输入参数为复杂类型时，`@Prop` 为深拷贝，`@Param` 为引用 |
| `@Link` | `@Param`、`@Event` | `@Link` 是框架封装的双向同步；V2 中由开发者通过 `@Param`、`@Event` 自己实现双向同步 |
| `@ObjectLink` | `@Param` | `@ObjectLink` 需要用 `@Observed` 装饰的 class 实例初始化，`@Param` 没有此限制 |
| `@Observed` | `@ObservedV2` | 两者能力不同。`@Observed` 可观察第一层属性，需要搭配 `@ObjectLink`；`@ObservedV2` 本身无观察能力，要观察属性需搭配 `@Trace` |
| `@Watch` | `@Monitor` | `@Watch` 能监听状态变量本身和第一层属性；`@Monitor` 搭配 `@Trace` 可以深层监听 |
| `@Provide` / `@Consume` | `@Provider` / `@Consumer` | 官方标注为兼容 |

几条容易被 Agent 忽略的规则：

- `@Local` 表示组件内部状态，无法从外部初始化，必须在组件内部初始化。
- `@Param` 表示组件外部输入，不允许在组件内部直接修改。它支持本地初始化，也支持外部传入；两者都没有时编译报错。如果装饰的是对象类型，子组件可以修改对象的属性，该修改会同步到数据源。
- `@Param` 只能在 `@ComponentV2` 组件中使用；写在 `@Component` 组件中会编译报错。`@Event` 同样只能用在 `@ComponentV2` 组件中。
- `@Once` 必须搭配 `@Param` 使用，只能在 `@ComponentV2` 组件中使用。搭配后，变量只在初始化时同步一次，并且可以在本地修改。
- `@Event` 装饰回调方法，配合 `@Param` 实现双向同步：子组件调用回调修改父组件的数据源，变化再同步回 `@Param`。`@Event` 装饰非方法类型的变量不会生效。

```ts
@ObservedV2
class Info {
  @Trace name: string;

  constructor(name: string) {
    this.name = name;
  }
}

@ComponentV2
struct NameEditor {
  @Require @Param info: Info;
  @Event onRename: (name: string) => void = (name: string) => {};

  build() {
    Button('改名')
      .onClick(() => {
        // 不允许在子组件里直接给 @Param 变量重新赋值
        // 需要整体替换时，通过 @Event 交给父组件修改数据源
        this.onRename('Jack');
      })
  }
}
```

上面的 `@Event` 写法对应官方「@Event 装饰器：规范组件输出」中的用法：回调的参数和返回值由开发者决定。

**给 Agent 的提示**：

```markdown
在 [组件路径] 上实现 [状态需求]。这个组件当前用的是 [V1 / V2]，工程 API 版本：[填写]。

必须遵守：
- 沿用该组件已有的版本，不要在同一次改动里顺手把组件从 V1 改成 V2，除非我明确要求迁移
- V2 组件只用 @Local、@Param、@Once、@Event、@Provider、@Consumer 等 V2 装饰器；V1 组件只用 V1 装饰器
- 组件内部状态在 V2 用 @Local，并且在组件内初始化
- 外部输入在 V2 用 @Param，不要在子组件里直接给 @Param 变量赋值；需要回写父组件时加 @Event
- 原来用 @Link 的双向同步，迁到 V2 时改成 @Param + @Event，不要找一个同名的 V2 @Link
- 需要观察嵌套对象属性时，说明用的是 V1 的 @Observed/@ObjectLink，还是 V2 的 @ObservedV2/@Trace
- 不要使用文档里没有的装饰器或参数

改完后列出本次用到的全部装饰器，逐个标明属于 V1 还是 V2。
```

---

### Step 3: V1 与 V2 互相传数据时按混用规则处理

迁移过程中 V1 组件和 V2 组件会同时存在。官方说明从 API version 19 开始，减少了对 V1 和 V2 混用场景的约束，并提供 `enableV2Compatibility` 和 `makeV1Observed` 处理迁移中的混用问题。工程 API 版本低于 19 时，不要套用下面的接口，先查官方针对 API version 19 之前的混用说明。

API version 19 及之后仍保留的限制：

1. V1 装饰器不能和 `@ObservedV2` 一起使用。`@ObservedV2` / `@Trace` 有独立的观察能力，也可以在 `@Component` 中使用，但框架不希望它和 V1 的观察能力混合使用。
2. V2 向 V1 传数据时，V1 不支持用装饰器接收 `@ObservedV2` 装饰的 class，否则编译报错。
3. V1 中的 `@Link` 只能被 V1 状态变量初始化。

另外，`@ObservedV2` 装饰器和 `@Trace` 装饰器的文档写明：`@ObservedV2`、`@Trace` 不能与 `@Observed`、`@Track` 混合使用；使用 `@ObservedV2` 与 `@Trace` 装饰的类不能和 `@State` 等 V1 装饰器混合使用，否则编译报错。

复杂类型数据的传递规则（API version 19 及之后）：

- **V1 传给 V2**：需要调用 `enableV2Compatibility`，否则无法实现两边的数据联动。官方建议在 V2 组件的构造处调用，例如 `SubComponentV2({ param: UIUtils.enableV2Compatibility(this.state) })`。如果在数据源声明处调用，数据源被整体重新赋值后，需要再次手动调用。
- **V2 传给 V1**：在 V2 中优先声明成 V1 的状态变量数据，并调用 `UIUtils.enableV2Compatibility`。如果希望双方数据联动，需要调用 `UIUtils.enableV2Compatibility(UIUtils.makeV1Observed())`，拉齐双方的观察能力。
- `enableV2Compatibility` 只能作用于 V1 的状态变量，否则返回入参自身。它不支持非 object 类型，也不支持 `undefined`、`null`。
- `makeV1Observed` 把不可观察的对象包装成 V1 可观察的对象，能力等同于 `@Observed`，返回值可以初始化 `@ObjectLink`。它不会递归执行，只包装第一层。
- 不使用 `enableV2Compatibility` 和 `makeV1Observed` 会导致双重代理问题：同一状态对象被 V1 和 V2 两套状态管理体系同时生成代理对象，引起监听逻辑冲突。

两个接口都从 `@kit.ArkUI` 导入 `UIUtils`。

**给 Agent 的提示**：

```markdown
这次改动需要在 V1 组件和 V2 组件之间传数据。工程 API 版本：[填写]。

先回答：
- 传递方向是 V1->V2 还是 V2->V1
- 传的是基本类型还是 class、数组等复杂类型
- 数据本身现在被哪一版的装饰器观察

然后按官方「状态管理V1和V2混用指导（API version 19及之后）」处理：
- V1->V2 传复杂类型，在 V2 组件构造处调用 UIUtils.enableV2Compatibility
- V2->V1 传复杂类型，按文档在 V2 侧声明成 V1 可观察的数据并调用 UIUtils.enableV2Compatibility；需要双方联动时配合 UIUtils.makeV1Observed
- 不要让 V1 装饰器和 @ObservedV2 一起使用
- 不要让 V1 的装饰器接收 @ObservedV2 装饰的 class
- API version 低于 19 时不要使用这两个接口，停下来说明

改动说明里写清传递方向、用到的接口，以及为什么这样不会产生双重代理。
```

---

### Step 4: 验证

1. **编译**。先看编译是否报错。装饰器用错组件、`@Param` 没有初始化、`@ObservedV2` 与 V1 装饰器混用，官方文档都给出了编译报错的例子。编译错误信息以本工程的工具链输出为准。
2. **装饰器清单**。让 Agent 列出改动中的组件装饰器和状态装饰器，人工对照版本，确认没有串台。
3. **交互刷新**。在预览器、模拟器或真机上触发交互，确认修改状态后 UI 跟着变。
4. **嵌套对象和数组**。如果改动涉及嵌套对象属性或数组元素，单独操作这些变化，确认需要刷新的 UI 确实刷新。V2 中非 `@Trace` 装饰的成员属性用在 UI 上，无法触发 UI 刷新。
5. **父子同步**。`@Param` 场景下，在父组件修改数据源，确认子组件同步；通过 `@Event` 回写时，确认父组件数据源和子组件显示一致。
6. **混用场景**。V1、V2 互相传数据时，分别在两边修改，确认另一边的显示同步更新，并且没有出现只在一边生效的情况。

**给 Agent 的提示**：

```markdown
不要声称已经完成。请列出：
- 改了哪些文件
- 每个组件的版本，以及用到的装饰器和所属版本
- 编译是否通过；如果没有实际编译，明确说明
- 我应该在预览器、模拟器或真机上做哪些操作，预期看到什么变化
- 涉及混用时，传递方向和用到的 UIUtils 接口

不要编造未在官方文档出现的编译命令或检查工具。
```

---

## 验收

- [ ] 已确认工程 API 版本，带版本标记的装饰器和接口都满足起始版本
- [ ] 每个改动的组件都确认了是 `@Component` 还是 `@ComponentV2`，没有同一个 struct 同时使用两者
- [ ] 新代码沿用的版本符合官方建议：新应用优先 V2；已有 V1 应用在满足需求时不被迫迁移
- [ ] `@ComponentV2` 组件里没有 V1 状态装饰器；`@Component` 组件里没有 `@Local`、`@Param`、`@Event` 等 V2 组件装饰器
- [ ] `@Local` 在组件内部初始化；`@Param` 有本地初始值或外部传入值，且子组件没有直接给它赋值
- [ ] 原来的 `@Link` 双向同步迁到 V2 时，改成了 `@Param` + `@Event`
- [ ] `@Prop` 迁到 `@Param` 时，已经考虑复杂类型从深拷贝变成引用带来的影响
- [ ] 需要观察嵌套属性时，V2 使用 `@ObservedV2` 搭配 `@Trace`，UI 上用到的属性已被 `@Trace` 装饰
- [ ] 混用场景中，V1 装饰器没有和 `@ObservedV2` 一起使用，V1 装饰器没有接收 `@ObservedV2` 装饰的 class
- [ ] V1、V2 之间传复杂类型时，按 API version 19 及之后的混用规则使用了 `enableV2Compatibility`，必要时配合 `makeV1Observed`
- [ ] 编译通过
- [ ] 交互后 UI 正确刷新；嵌套对象、数组元素和父子同步都单独验证过
- [ ] 代码里没有本次未核对的装饰器、API、版本号或命令

---

## 相关资源

版本选择与迁移：

- [状态管理概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-state-management-overview)：V1、V2 的版本介绍、装饰器总览和能力对比
- [V1-V2迁移概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-v1-v2-migration)：V1 与 V2 使用指引、能力对照迁移表、逐步迁移策略

组件与装饰器：

- [创建自定义组件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-create-custom-components)：`@Component` 与 `@ComponentV2` 的区别和使用限制
- [@Local装饰器：组件内部状态](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-local)
- [@Param装饰器：组件外部输入](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-param)
- [@Once装饰器：初始化同步一次](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-once)
- [@Event装饰器：规范组件输出](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-event)
- [@ObservedV2装饰器和@Trace装饰器：类属性变化观测](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-observedv2-and-trace)
- [@Monitor装饰器：状态变量修改异步监听](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-monitor)

混用：

- [状态管理V1和V2混用指导（API version 19及之后）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-v1-v2-mixusage)：限制条件、`makeV1Observed`、`enableV2Compatibility` 和混用规则
