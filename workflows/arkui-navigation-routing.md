# ArkUI 组件导航（Navigation）与系统路由表

**让编码 Agent 用官方推荐的 Navigation，而不是默认生成已不推荐的 `@ohos.router`**

> 作者：Loong (SSLoong) | 日期：2026-12-18

编码 Agent 在鸿蒙项目里写路由时，常被旧资料带偏：默认生成官方已不推荐的 `@ohos.router`（`router.pushUrl` + `main_pages.json`），或在已接入 `Navigation` 的工程里继续混用 `getUIContext().getRouter()`。另一类常见错误发生在系统路由表：`module.json5` 的 `routerMap` 字段写错、`router_map.json` 缺 `name` / `pageSourceFile` / `buildFunction`，以及把 `@Entry` 页面的 `onPageShow` / `onPageHide` 原样搬进 `NavDestination`，或漏接 `onReady` 拿不到 `NavPathStack`。

本工作流约定：先确认工程当前用的是 Router 还是 Navigation、是否已声明系统路由表；新页面优先走 `Navigation` + 系统路由表解耦；把栈操作从 Router API 对照迁到 `NavPathStack`；生命周期按 `NavDestination` 组件事件处理，并核对嵌套边界；最后按清单验收跳转、返回与前后台切换。

下文的组件、字段、栈方法和生命周期名称均来自华为 HarmonyOS / ArkUI 官方文档。工程 API 版本未确认时，不要使用带版本标记的接口。

---

## 目标

- 改动前判断工程是仍在用 `@ohos.router`，还是已经以 `Navigation` 为主
- 新页面或迁移目标优先采用组件导航 `Navigation`，而不是继续扩 `main_pages.json` + `pushUrl`
- 用系统路由表声明子页面：`module.json5` 的 `routerMap` 指向 profile，`router_map.json` 写清 `name`、`pageSourceFile`、`buildFunction`、`data`
- 子页面根容器用 `NavDestination`，在 `onReady` 中从 `NavDestinationContext` 取得 `NavPathStack`
- 栈操作按官方对照表从 Router 迁到 `NavPathStack`（`pushPath` / `pop` / `replacePath` 等）
- 生命周期按 `NavDestination` 组件事件迁移，不混淆 `@Entry` 页面回调
- 改动后让 Agent 列出路由表条目、栈方法与生命周期映射，并在预览器、模拟器或真机上核对跳转与返回

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 新应用或新模块要加页面跳转 | 优先 `Navigation` + 系统路由表，不要默认生成 `@ohos.router` |
| 已有工程大量使用 `pushUrl` / `main_pages.json`，要逐步迁到 Navigation | 先定宿主页与 `NavPathStack`，再按页面迁栈操作和生命周期 |
| Agent 生成了 `router.pushUrl`，但工程已绑定 `Navigation(this.pathStack)` | 停掉 Router 写法，改用 `pathStack.pushPath` / `pushPathByName` 等 |
| 跨 HSP / HAR 做页面解耦 | 系统路由表比 Router 的 `@Entry({ routeName })` + 显式 `import` 更利于解耦 |
| 需要返回拦截、精细清栈或按名移除页面 | 用 `NavPathStack.setInterception`、`removeByName`、`clear` 等，不要硬套 Router 的有限 API |

不适合本工作流单独解决的情况：业务鉴权规则本身、页面视觉规范、以及窗口断点下的分栏布局细节。分栏可用 `NavigationMode.Split` / `Auto`，但列宽与断点策略应另按布局工作流处理。

---

## 步骤

### Step 1: 先确认路由现状与工程上下文

人工先确认这些事实，再让 Agent 改代码：

1. 工程实际使用的 API 版本。下文凡是写了「API version ×」的说明，都以这个版本为准。
2. 当前主导航是 `@ohos.router`（`main_pages.json` + `pushUrl`），还是已经有 `Navigation` + `NavPathStack`。
3. 是否已在模块 `module.json5` 中声明 `"routerMap": "$profile:router_map"`（或对应 profile 文件名），以及 `resources/base/profile/` 下是否已有路由表文件。
4. 这次是新建子页面接入，还是把现有 `@Entry` 页面迁进 `NavDestination`。
5. 是否需要跨包（HSP / HAR）路由；跨包时优先系统路由表，而不是继续堆 Router 的显式 import。

官方选型：组件导航 `Navigation` 是推荐方案；`@ohos.router` 标注为不推荐。核心对象：

| 对象 | 作用 |
|------|------|
| `Navigation` | 路由导航根视图容器；绑定 `NavPathStack`，例如 `Navigation(this.pathStack)` |
| `NavBar` | 直接挂在 `Navigation` 下的导航栏 / 主页，不在页面栈中；可用 `hideNavBar` 隐藏（单栏应用常隐藏） |
| `NavDestination` | 子页面根容器；路由操作针对它 |
| `NavPathStack` | 导航控制器，可继承扩展 |

`NavigationMode`：

| 模式 | 说明 |
|------|------|
| `NavigationMode.Stack` | 单栏 |
| `NavigationMode.Split` | 分栏 |
| `NavigationMode.Auto` | 自适应；官方说明以 600vp 宽度为阈值切换单栏 / 双栏 |

**给 Agent 的提示**：

```markdown
先不要改代码。根据已打开的文件和我补充的工程 API 版本，列出：

1. 工程当前主导航是 @ohos.router 还是 Navigation / NavPathStack
2. module.json5 是否已声明 routerMap；profile 下是否已有 router_map.json（或等价文件）
3. 涉及的页面是 @Entry 页面，还是已有 NavDestination
4. 这次目标是新建子页面接入系统路由表，还是从 Router 迁到 Navigation
5. 是否涉及跨包（HSP / HAR）

工程 API 版本：[填写]。不确定的地方标出来，不要猜，也不要默认继续写 pushUrl。
```

---

### Step 2: 用 Navigation + 系统路由表接入子页面

推荐解耦做法是系统路由表，而不是把所有目的页硬编码进导航容器，也不是继续往 `main_pages.json` 加 `@Entry` 页面。

1. 在模块 `module.json5` 中声明：

```json5
"routerMap": "$profile:router_map"
```

profile 文件名以工程实际为准；`$profile:` 后的名字要和 `resources/base/profile/` 下的文件对应。

2. 在 `resources/base/profile/router_map.json` 中声明 `routerMap` 数组。每项至少包含：

| 字段 | 含义 |
|------|------|
| `name` | 路由名，后续 `pushPathByName` 等按名跳转用它 |
| `pageSourceFile` | 子页面源文件路径 |
| `buildFunction` | 导出的 `@Builder` 构造函数名 |
| `data` | 附加数据（按业务需要填写；没有就按官方示例留空对象或文档约定字段） |

3. 目标子页面导出对应的 `@Builder` 构造函数，根容器为 `NavDestination`。在 `onReady` 中获取 `NavPathStack`，不要硬编码全局变量，也不要回退到 `router`：

```ts
@Builder
export function PageFooBuilder() {
  PageFoo()
}

@Component
struct PageFoo {
  pathStack: NavPathStack = new NavPathStack()

  build() {
    NavDestination() {
      // 页面内容
    }
    .title('Foo')
    .onReady((context: NavDestinationContext) => {
      this.pathStack = context.pathStack
    })
  }
}
```

宿主侧用 `Navigation(this.pathStack)` 挂上栈；单栏应用若主页不走 `NavBar`，按产品需要设置 `hideNavBar`。子页面内容放进 `NavDestination`，不要继续为同一跳转目标新建 `@Entry` + `main_pages.json` 条目，除非这次明确只做 Router 存量修补。

跨包（HSP / HAR）时：Router 依赖 `@Entry({ routeName })` 并常要显式 `import(...)`；Navigation 结合系统路由表更利于模块解耦。把路由名和 `pageSourceFile` 配进提供方模块的路由表，调用方按名入栈，避免把实现细节耦进调用方。

**给 Agent 的提示**：

```markdown
在 [模块 / 页面路径] 接入新的 Navigation 子页面。[页面名] 路由名定为 [name]。工程 API 版本：[填写]。

必须遵守：
- 使用 Navigation + NavPathStack，不要新增 @ohos.router / pushUrl / main_pages.json 条目（除非我明确要求只改 Router 存量）
- 在 module.json5 声明 routerMap，指向正确的 $profile 文件
- 在 resources/base/profile 的路由表里追加 name、pageSourceFile、buildFunction、data
- 子页面导出 @Builder，根容器是 NavDestination
- 在 onReady((context: NavDestinationContext) => { ... }) 里取得 pathStack，不要发明全局单例，不要混用 getRouter()
- 单栏场景若需隐藏 NavBar，使用 hideNavBar；不要编造未给出的 Navigation 属性
- 跨包时优先系统路由表解耦，说明 name 落在哪个模块

改完后列出：改动的文件、路由表新增项、Builder 名称，以及宿主如何持有 NavPathStack。
```

---

### Step 3: 迁移栈操作与生命周期

#### 栈操作对照

把 Router 调用换成 `NavPathStack` 方法。常用对照：

| 意图 | Router（不推荐继续扩） | Navigation / NavPathStack |
|------|------------------------|---------------------------|
| 跳转 | `getUIContext().getRouter().pushUrl` | `pathStack.pushPath` / `pushPathByName` / `pushDestination` |
| 返回 | `back` | `pop` / `popToIndex` / `popToName` |
| 替换 | `replaceUrl` | `replacePath` / `replacePathByName` |
| 清栈与精细操作 | 能力有限 | `clear`、`size`、`removeByName`、`removeByIndexes`、`getAllPathName`、`getParamByIndex`、`getParamByName`、`moveToTop`、`moveIndexToTop` |
| 路由拦截 | 无内置拦截；`showAlertBeforeBackPage` 那类返回前提示 | `NavPathStack.setInterception`（在 Navigation 里用拦截实现） |
| 生命周期监听 | `routerPageUpdate` | `UIObserver.on('navDestinationUpdate')` |

按名跳转时，`name` 必须与系统路由表一致。需要带参数时，用官方 `pushPath` / `pushPathByName` 等接口的参数字段，不要把参数塞进未约定的全局对象。

#### 生命周期迁移

Router 的 `@Entry` 页面回调：

- `aboutToAppear`
- `onPageShow`
- `onPageHide`
- `aboutToDisappear`

`NavDestination` 组件事件（不要和上面一一同名硬套）：

- `onWillAppear`、`onAppear`
- `onWillShow`、`onShown`
- `onWillHide`、`onHidden`
- `onWillDisappear`、`onDisAppear`
- 以及 `onReady`、`onBackPressed`

迁移时按「页面可见 / 消失」语义重挂到 `NavDestination` 事件，而不是假设 `onPageShow` 在子页面上仍然存在。

嵌套边界（官方说明）：

- Router 页面跳转会影响其内部 Navigation 页面的生命周期。
- Navigation 内部子页面跳转**不会**触发宿主 Router 页面的 `onPageShow` / `onPageHide`。
- 应用前后台切换会同时触发两者。

因此：埋点、刷新、音视频暂停若挂在宿主 `@Entry` 的 `onPageShow` / `onPageHide` 上，迁到纯 Navigation 子页面栈后可能不再触发；应挂到对应 `NavDestination` 的 `onShown` / `onHidden` 等事件，或用 `UIObserver.on('navDestinationUpdate')` 做统一观察。

#### 动效注意点

- 自定义转场：`Navigation` 通过 `customNavContentTransition` 实现。
- 共享元素转场配合 `geometryTransition`（在 `NavDestination` 之间共享）。
- Dialog 类型的 `NavDestination`：API version 13 之前默认无转场动画；从 API version 13 开始支持系统转场动画。工程 API 版本未确认或低于 13 时，不要按「Dialog 一定有系统转场」来写验收预期。

**给 Agent 的提示**：

```markdown
把 [文件 / 页面] 中的路由调用从 Router 迁到 NavPathStack，并校正生命周期。工程 API 版本：[填写]。

必须遵守：
- pushUrl → pushPath / pushPathByName / pushDestination（按是否走系统路由表选）
- back → pop / popToIndex / popToName
- replaceUrl → replacePath / replacePathByName
- 返回拦截用 pathStack.setInterception，不要假设 Navigation 里还有 showAlertBeforeBackPage 同款 API
- 不要在 NavDestination 子页面继续写 onPageShow / onPageHide；改用 onWillShow / onShown / onWillHide / onHidden 等
- 需要全局观察时用 UIObserver.on('navDestinationUpdate')，不要继续用 routerPageUpdate
- 说明宿主 Router 页面与内部 Navigation 的嵌套边界：内部子页面跳转不会触发宿主 onPageShow / onPageHide
- 自定义转场只用已核对的 customNavContentTransition / geometryTransition；Dialog 转场是否有系统动画要对照 API version 13 分界
- 不要编造未在官方文档出现的栈方法或生命周期名

改动说明里给出：旧 API → 新 API 对照表，以及每个原 onPageShow/onPageHide 迁到了哪个 NavDestination 事件。
```

---

### Step 4: 验证

1. **编译**。路由表 `name` / `pageSourceFile` / `buildFunction` 写错、Builder 未导出、`NavDestination` 外层结构不对，通常会在编译或运行期立刻暴露。以本工程工具链输出为准。
2. **路由表与栈**。让 Agent 列出本次新增或修改的路由名、对应 Builder、以及所有 `push*` / `pop*` / `replace*` / `setInterception` 调用点。
3. **跳转与返回**。在预览器、模拟器或真机上：按名进入子页面，系统返回键 / 导航返回是否 `pop` 正确；`replace` 后返回栈是否符合预期；`popToName` / `clear` 若有使用，单独测。
4. **生命周期**。进入、离开子页面时，确认刷新 / 暂停逻辑挂在 `NavDestination` 事件上；若仍有 Router 宿主页包裹 Navigation，验证「内部跳转不触发宿主 `onPageShow` / `onPageHide`」，以及前后台切换两者都会触发。
5. **跨包**。若走 HSP / HAR，从调用方按路由名进入，确认不依赖错误的显式页面 import 才能编译通过。
6. **动效（如有）**。自定义转场与共享元素只在已实现时验收；Dialog 类型 `NavDestination` 在 API version 13 前后的默认动画差异不要误判为实现失败。

**给 Agent 的提示**：

```markdown
不要声称路由迁移已经完成。请列出：

- 改了哪些文件
- 系统路由表新增或修改的 name / pageSourceFile / buildFunction
- 每个旧 Router 调用对应的 NavPathStack 方法
- 生命周期从哪些 @Entry 回调迁到了哪些 NavDestination 事件
- 编译是否通过；如果没有实际编译，明确说明
- 我应该在预览器、模拟器或真机上做哪些跳转、返回、前后台切换，预期看到什么

不要编造未在官方文档出现的编译命令、路由字段或检查工具。
```

---

## 验收

- [ ] 已确认工程 API 版本；带版本标记的说明（例如 Dialog `NavDestination` 转场自 API version 13）都按该版本理解
- [ ] 新页面或本次迁移目标使用 `Navigation` + `NavPathStack`，没有把 `@ohos.router` 当作推荐默认方案继续扩展
- [ ] `module.json5` 已正确声明 `routerMap`，profile 路由表含 `name`、`pageSourceFile`、`buildFunction`、`data`
- [ ] 子页面导出 `@Builder`，根容器为 `NavDestination`，并在 `onReady` 中从 `NavDestinationContext` 获取 `pathStack`
- [ ] 跳转 / 返回 / 替换已按对照表使用 `pushPath`（或 `pushPathByName` / `pushDestination`）、`pop`（或 `popToIndex` / `popToName`）、`replacePath`（或 `replacePathByName`）
- [ ] 需要拦截时使用 `NavPathStack.setInterception`；需要观察时使用 `UIObserver.on('navDestinationUpdate')`
- [ ] 没有在 `NavDestination` 上继续依赖 `onPageShow` / `onPageHide`；可见性逻辑已挂到对应组件事件
- [ ] 已理解嵌套边界：Navigation 内部跳转不触发宿主 Router 页的 `onPageShow` / `onPageHide`；前后台切换两者都会触发
- [ ] 跨包场景优先系统路由表解耦，而不是 Router 的 `@Entry({ routeName })` + 显式 import 旧路径
- [ ] 编译通过
- [ ] 真机或模拟器上验证过进入、返回、必要的替换 / 清栈；有拦截或动效时单独验证过
- [ ] 代码里没有本次未核对的 API、路由字段、版本号或命令

---

## 相关资源

选型与迁移：

- [组件导航和页面路由概述](https://developer.huawei.com/consumer/cn/doc/harmonyOS-guides/arkts-navigation-introduction)：`Navigation` 与 Router 的定位；官方推荐组件导航
- [Navigation 基础架构介绍](https://developer.huawei.com/consumer/cn/doc/HarmonyOS-Guides/arkts-navigation-architecture)：`Navigation`、`NavBar`、`NavDestination`、`NavPathStack` 与系统路由表
- [Router 切换 Navigation](https://developer.huawei.com/consumer/cn/doc/harmonyos-Guides/arkts-router-to-navigation)：栈操作对照、生命周期对照、嵌套规则与拦截迁移

API 参考：

- [Navigation](https://developer.huawei.com/consumer/cn/doc/HarmonyOS-references/ts-basic-components-navigation)：容器、模式、`customNavContentTransition` 等
- [NavDestination](https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V5/ts-basic-components-navdestination-V5)：子页面根容器、`onReady`、组件生命周期事件
