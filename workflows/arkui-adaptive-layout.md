# ArkUI 多设备自适应布局

**用 AI 把 ArkUI 页面做成随窗口变化仍然可用的布局**

> 作者：Loong (SSLoong) | 日期：2026-12-16

窗口会因为旋转、折叠、分屏和自由窗口改变尺寸。编码 Agent 如果按「手机 / 平板」写死分支，或者把两套断点混成一套，页面会在错误的宽度上换列、留白或重叠。本工作流约定：先收集窗口与 API 版本，区域内用自适应能力消化连续变化，跨断点再用栅格和响应式组件改结构，最后在预览器和真实窗口形态上验收。

下文的属性、断点名称和用法均来自华为 HarmonyOS / ArkUI 官方文档。工程 API 版本未确认时，不要使用带版本标记的接口。

---

## 目标

- 区分自适应布局和响应式布局，并按这个顺序改页面
- 用窗口宽度断点、纵向断点描述当前窗口，而不是按设备型号分支
- 用 `GridRow` / `GridCol` 做栅格时，显式写出会命中的 `columns`、`span`，并选对断点参照物
- 重复内容按断点调整 `List` 的 `lanes` 或 `Grid` 的 `columnsTemplate`
- 交给编码 Agent 的上下文里带上目标断点、现有容器和官方文档链接
- 在预览器和窗口尺寸变化后按验收清单核对

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 同一页面要在不同窗口宽度下保持可用 | 先自适应，跨断点再改列数或结构 |
| 卡片、商品、文章等重复内容在宽窗口上过稀 | 用 `GridRow` 自动换行，或按断点增加 `List.lanes` / `Grid` 列数 |
| 侧栏在窄窗口挡住内容、宽窗口又该并排 | 按横向断点切换 `SideBarContainer` 的类型和宽度 |
| 局部区域宽度会变、整窗宽度不变 | `GridRow` 的 `reference` 用 `BreakpointsReference.ComponentSize` |
| 只是间距、比例、优先级随容器连续变化 | 停在七种自适应能力，不必为每个宽度各写一套页面 |

不适合本工作流单独解决的情况：业务数据分页、导航栈设计和视觉规范本身。那些决定之后，再回到这里做布局。

---

## 步骤

### Step 1: 先给 Agent 窗口和工程上下文

人工先确认这些事实，再让 Agent 改代码：

1. 工程实际使用的 API 版本。下文凡是写了「API version ×」的接口，都以这个版本为准。
2. 页面要覆盖的窗口，而不是设备名单。官方说明断点面向窗口：全屏、分屏、自由窗口可能落入不同断点，相同断点使用相同布局。
3. 每个目标断点下，区域是继续拉伸，还是要改列数、换行或改成侧栏。
4. 现有根容器是 `Row` / `Column` / `Flex`、`GridRow`、`List`、`Grid` 还是 `SideBarContainer`。

窗口宽度断点用 `UIContext.getWindowWidthBreakpoint()` 获取，返回 `WidthBreakpoint`（API version 13 起，Stage 模型）。典型设备的默认阈值如下，个别设备可能通过产品化配置调整阈值：

| 枚举 | 说明 |
|------|------|
| `WidthBreakpoint.WIDTH_XS` | 窗口宽度小于 320vp。窗口宽度为 0vp 时也返回该值 |
| `WidthBreakpoint.WIDTH_SM` | 大于等于 320vp，且小于 600vp |
| `WidthBreakpoint.WIDTH_MD` | 大于等于 600vp，且小于 840vp |
| `WidthBreakpoint.WIDTH_LG` | 大于等于 840vp，且小于 1440vp |
| `WidthBreakpoint.WIDTH_XL` | 大于等于 1440vp |

窗口高宽比用 `UIContext.getWindowHeightBreakpoint()`，返回 `HeightBreakpoint`（同样从 API version 13 起）：

| 枚举 | 说明 |
|------|------|
| `HeightBreakpoint.HEIGHT_SM` | 高宽比小于 0.8 |
| `HeightBreakpoint.HEIGHT_MD` | 高宽比大于等于 0.8，且小于 1.2 |
| `HeightBreakpoint.HEIGHT_LG` | 高宽比大于等于 1.2 |

横向断点回答「窗口有多宽」，纵向断点回答「窗口偏扁、接近方形，还是偏高」。手机横屏、类方形小窗这类只看宽度会撞车的布局，要两个一起判断。最佳实践里的建议区间与上表一致；`xs` 在该文档中写作 `(0, 320)`，枚举说明则是「小于 320vp」。实现时以 `WidthBreakpoint` 的返回值为准，并用 `getWindowProperties()` 核对实际窗口宽高。

`GridRow` 有另一套默认断点，不要和上表混用：

| 断点 | 默认范围（vp） |
|------|----------------|
| xs | [0, 320) |
| sm | [320, 600) |
| md | [600, 840) |
| lg | [840, +∞) |

默认 `breakpoints.value` 是 `["320vp", "600vp", "840vp"]`，此时没有单独的 xl。要让栅格的 lg / xl 与窗口断点对齐，把 `1440vp` 写进单调递增数组。数组最多 5 个值，对应 xs、sm、md、lg、xl、xxl 最多 6 档。窗口断点枚举本身没有 `xxl`。

**给 Agent 的提示**：

```markdown
先不要改代码。根据已打开的页面和我补充的工程 API 版本，列出：

1. 当前根容器和会随窗口变化的区域
2. 哪些变化是区域内连续伸缩，哪些必须在断点切换时改结构
3. 准备覆盖的 WidthBreakpoint，以及是否需要 HeightBreakpoint
4. 如果使用 GridRow，breakpoints.value 打算怎么设，reference 用窗口还是容器

不要新增文档里没有的属性。不确定就标出来。
```

---

### Step 2: 区域内先用自适应能力

官方把自适应布局定义为：外部容器大小变化时，元素按占比、固定宽高比、显示优先级等相对关系连续变化。它适合页面**内部**一块区域。响应式布局则按断点、栅格或媒体特征做不连续变化，适合区域**之间**的结构差异。

七种自适应能力可以单独用，也可以叠加：

| 能力 | 什么时候用 | 用法 |
|------|------------|------|
| 拉伸 | 多出来的空间应进指定区域，空间不足时指定区域收缩 | `Flex` 子组件的 `flexGrow`、`flexShrink`。父组件是 `Row`、`Column` 或 `Flex` 时，也可以用 `Blank` 吃掉剩余空间 |
| 均分 | 个数固定，间距随容器均匀变化，例如工具栏 | `justifyContent` 设为 `FlexAlign.SpaceEvenly` |
| 占比 | 兄弟组件按比例分主轴 | 父组件宽高的百分比，或 `layoutWeight` |
| 缩放 | 容器变了，宽高比不能变，例如图片、视频 | `aspectRatio`。它表示 width/height |
| 延伸 | 子组件按顺序随容器出现或收起 | `List`，或 `Scroll` 包住 `Row` / `Column` |
| 隐藏 | 空间不够时按优先级整组隐藏 | `displayPriority` |
| 折行 | 一行放不下就换到下一行 | `Flex({ wrap: FlexWrap.Wrap })` |

`layoutWeight` 只在父容器是 `Row`、`Column` 或 `Flex` 时生效。生效值大于 0 的子组件按权重分配主轴剩余空间，并忽略自身的宽或高；`minWidth` / `minHeight` 仍保留。只要有一个子组件的 `layoutWeight` 大于 0，这个容器里的子组件就不再按 `flexGrow` / `flexShrink` 布局。百分比和 `layoutWeight` 不要同时当成都会生效。

`aspectRatio` 在同时设置了宽和高时，高度会按 `width / aspectRatio` 重算，显式高度不生效。小于等于 0 不生效。`constraintSize` 的 `maxWidth` / `maxHeight` 优先于 `aspectRatio`。

`displayPriority` 只在 `Row`、`Column` 和单行 `Flex` 中生效。优先级看数值的整数部分，越大越优先保留；不大于 1 的值优先级相同。某一档被隐藏时，更低优先级的子组件也会被隐藏。它和 `FlexWrap.Wrap` 不是同一层能力：折行后的多行 `Flex` 不再是这里说的单行容器。

```ts
Row() {
  Text('标题')
  Blank()
  Text('操作')
}
.width('100%')

Column() {
  Row() {
    Text('上一首')
  }
  .layoutWeight(1)

  Row() {
    Text('播放')
  }
  .layoutWeight(1)

  Row() {
    Text('下一首')
  }
  .layoutWeight(1)
}
.width('100%')

Flex({ wrap: FlexWrap.Wrap, justifyContent: FlexAlign.SpaceEvenly }) {
  // 放不下时换行；SpaceEvenly 时子组件间距均等
}
```

`justifyContent` 为 `SpaceBetween`、`SpaceAround` 或 `SpaceEvenly` 时，`Flex` 的 `space` 不生效。

**给 Agent 的提示**：

```markdown
只改 [页面或组件路径] 内部的连续布局，不要新增断点分支。

约束：
- 拉伸用 flexGrow / flexShrink，或在 Row、Column、Flex 里用 Blank
- 均分用 FlexAlign.SpaceEvenly
- 占比用百分比或 layoutWeight；layoutWeight 大于 0 后，不要再依赖 flexGrow / flexShrink
- 需要固定宽高比时用 aspectRatio，并检查会不会被同时设置的宽高或 constraintSize 覆盖
- 空间不足要隐藏次要内容时用 displayPriority，只放在 Row、Column 或单行 Flex 里
- 需要换行时用 Flex({ wrap: FlexWrap.Wrap })

列数、侧栏显隐、单栏变双栏不要写在这一步。改完说明每个区域用了哪一种能力。
```

---

### Step 3: 跨断点再用栅格和响应式组件

官方的四种响应式能力是：断点、媒体查询、栅格、响应式组件。响应式组件包括 `Tabs`、`Swiper`、`Grid`、`List`、`GridRow`，以及用于分栏的 `SideBarContainer`、`Navigation`。`Tabs` 和 `Navigation` 的具体属性以组件参考为准，本工作流不展开未在下文核对过的参数。

#### 读取断点

按页面需要选一种，不要同时发明一套新阈值：

- 整页跟随窗口：在组件里调用 `this.getUIContext().getWindowWidthBreakpoint()` 和 `getWindowHeightBreakpoint()`。窗口尺寸变化后要重新读取。最佳实践在窗口的 `windowSizeChange` 回调里更新断点。
- 只想让栅格自己换列：把列数写进 `GridRow` 的 `columns` 和 `GridCol` 的 `span`，用 `onBreakpointChange` 观察当前断点。回调参数是 `"xs"`、`"sm"`、`"md"`、`"lg"`、`"xl"`、`"xxl"` 之一。
- 需要按自定义宽度阈值刷新状态：用 `UIContext.getMediaQuery().matchMediaSync` 监听。官方示例的条件形如 `(320vp<=width<600vp)`，最后一档用 `(840vp<=width)`。监听在组件消失时 `off('change')`。
- API version 22 起，还可以用 `@Env(SystemProperties.BREAK_POINT)` 读取窗口断点并随窗口尺寸刷新。字段和初始化方式以 [@Env：环境变量](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-env-system-property) 为准，不要凭记忆补字段。

#### 栅格

`GridRow` 只和 `GridCol` 一起用。`columns`、`gutter`、`breakpoints`、`direction` 在 `GridRow` 上；`span`、`offset`、`order` 在 `GridCol` 上。`span` 为 0 的列不参与布局。`direction` 用 `GridRowDirection.Row` 或 `GridRowDirection.RowReverse`。

`breakpoints.reference`：

| 值 | 含义 |
|----|------|
| `BreakpointsReference.WindowSize` | 按应用窗口宽度切换。默认值，适合整页 |
| `BreakpointsReference.ComponentSize` | 按这一个 `GridRow` 自己的宽度切换。窗口不变、侧栏拖动导致内容区变窄时用它 |

`reference` 为 `ComponentSize` 时，不要在 `onBreakpointChange` 里修改这个 `GridRow` 的 `padding` 或 `margin`，否则尺寸计算可能循环触发。

`columns` 的默认值随 API 版本变化：API version 20 之前未设置时为 12；API version 20 及以后默认 `{ xs: 2, sm: 4, md: 8, lg: 12, xl: 12, xxl: 12 }`。只写了部分断点时，系统会按相邻断点补全，API version 20 前后的补全方向不同。`GridCol.span` 同样如此，API version 20 之前缺少更小断点时回退到默认值 1，之后会用已配置的更大断点补全。`offset` 和 `order` 的继承规则在 API version 20 之后保持原样。把会命中的断点都写上。

下面的列数只说明写法。`value` 有 4 个数时启用 xs 到 xl，不会进入 xxl。

```ts
GridRow({
  columns: { xs: 4, sm: 4, md: 8, lg: 12, xl: 12 },
  gutter: { x: 12, y: 12 },
  breakpoints: {
    value: ['320vp', '600vp', '840vp', '1440vp'],
    reference: BreakpointsReference.WindowSize
  }
}) {
  GridCol({ span: { xs: 4, sm: 4, md: 4, lg: 6, xl: 4 } }) {
    // 卡片内容
  }
}
.onBreakpointChange((breakpoint: string) => {
  this.currentBreakpoint = breakpoint
})
```

`gutter` 也可以是一个长度，同时表示水平和垂直间距。子组件总列数超过当前断点的 `columns` 时会换行。

#### 重复列表和网格

竖向 `List` 的 `lanes` 表示列数，横向 `List` 的 `lanes` 表示行数。第二参数是交叉轴间距，小于等于 1 列或 1 行时不生效。

```ts
List({ space: 8 }) {
  // ListItem
}
.lanes(2, 12)
```

API version 22 起，`lanes` 还可以传入 `ItemFillPolicy`。例如 `{ fillType: PresetFillType.BREAKPOINT_SM2MD3LG5 }` 表示组件宽度落在 sm 及更小断点时 2 列、md 时 3 列、lg 及更大时 5 列。这套列数按组件宽度断点计算，和窗口 `WidthBreakpoint` 不是同一次判断。竖向多列时，`ListItemGroup` 独占一行。

`Grid` 用 `columnsTemplate` 设列，用 `columnsGap`、`rowsGap` 设间距。最佳实践按横向断点切换列模板，例如 `` `repeat(${列数}, 1fr)` ``。不设行数时，行数由元素数量和列数决定。高度不齐的内容用瀑布流 `WaterFlow`，不要用 `Grid` 硬对齐。

#### 侧栏

页面级分栏可以按横向断点切换 `SideBarContainer`。最佳实践的做法是：窄窗口用 `SideBarContainerType.Overlay` 让侧栏浮在内容上，更宽的窗口用 `SideBarContainerType.Embed` 并排，再用 `showSideBar` 和 `sideBarWidth` 控制是否显示和宽度。第一个子组件是侧栏，第二个是内容。

```ts
SideBarContainer(this.widthBp === WidthBreakpoint.WIDTH_SM
  ? SideBarContainerType.Overlay
  : SideBarContainerType.Embed) {
  Column() {
    // 侧栏
  }

  Column() {
    // 内容
  }
}
.showSideBar(this.showSideBar)
.sideBarWidth('40%')
```

宽度百分比、显隐时机以设计为准。拖动范围需要限制时，官方示例还使用了 `minSideBarWidth`、`maxSideBarWidth` 和 `autoHide`。

**给 Agent 的提示**：

```markdown
在 [页面路径] 上补响应式布局。工程 API 版本：[填写]。目标横向断点：[例如 sm / md / lg]。

必须遵守：
- 断点描述窗口，不按设备型号写 if
- 窗口断点用 WidthBreakpoint / HeightBreakpoint；GridRow 若要出现独立的 xl，breakpoints.value 必须包含 '1440vp'
- columns 和 span 把会命中的断点都写出来，不要依赖 API version 20 前后不同的继承补全
- 整页栅格用 BreakpointsReference.WindowSize；只有容器自身变宽时才用 ComponentSize
- ComponentSize 时，禁止在 onBreakpointChange 里改这个 GridRow 的 padding 或 margin
- 重复列表优先用 List.lanes；规则网格用 Grid.columnsTemplate。API version 22 的 ItemFillPolicy 只有工程版本够得到才能用
- 侧栏用 SideBarContainer，窄窗口 Overlay、更宽 Embed 只是一种已核对的做法，宽度按设计稿
- 不要编造 Navigation、Tabs 或其他组件上未给出的属性；缺文档就停下来问

改动说明里写清每个断点的列数、间距和侧栏状态。
```

---

### Step 4: 验证

不要只看一种设备的默认竖屏。

1. **组件预览**。在 DevEco Studio 的 ArkUI 预览器里用 `@Preview` 指定 `deviceType`、`width`、`height`、`dpi`、`orientation`（`portrait` 或 `landscape`）。文档中的宽高单位是 px。同一个文件里最多 10 个 `@Preview`。
2. **多断点预览**。DevEco Studio 文档写明从 26.0.0 版本开始，带 `@Entry` 的页面可以同时看 8 个典型档位。该模式不支持实时预览和极速预览。
3. **多设备预览器**。鸿蒙电脑版 DevEco Studio 可以选择多个预置或自定义设备运行，折叠设备上可以切换折叠 / 展开。自定义设备要填写分辨率和 DPI。
4. **窗口变化**。在模拟器或真机上旋转、折叠、分屏或调整自由窗口，确认断点跟着窗口走。全屏宽高可以用窗口的 `getWindowProperties()` 核对。`GridRow` 页面把 `onBreakpointChange` 的当前值临时显示出来，先确认断点，再看排版。
5. **参照物**。内容区被侧栏占掉宽度时，分别看 `WindowSize` 和 `ComponentSize` 哪一个符合设计。前者看整窗，后者看栅格自己。

预览器用来尽早对比档位。产品化配置可能调整个别设备的断点阈值，所以目标设备上仍要用实际窗口宽高复核。

**给 Agent 的提示**：

```markdown
不要声称已经适配完成。请列出：
- 改了哪些文件
- 每个目标断点下预期的列数、折行、显隐和侧栏状态
- 我应该在预览器里改哪些 @Preview 的 width / orientation，或在真机上做哪些窗口操作
- 哪些接口因为工程 API 版本不够而没有使用

不要新增未在官方文档出现的编译命令或预览参数。
```

---

## 验收

- [ ] 窄窗口上没有把宽窗口的多列或并排侧栏直接套上来
- [ ] 横向断点至少覆盖了约定的 sm、md、lg；需要电脑或超宽窗口时覆盖 `WIDTH_XL`
- [ ] 横屏或类方形窗口如果会和竖屏撞进同一宽度断点，已经用 `HeightBreakpoint` 分开
- [ ] `GridRow` 的 `breakpoints.value` 与窗口断点的 1440vp 分界一致，或者文档中写明了为什么沿用默认 lg 直到无穷
- [ ] 会命中的 `columns` 和 `span` 都显式写出；`span` 没有超过该断点的列数却还被当成单行
- [ ] `layoutWeight`、`aspectRatio`、`displayPriority` 的生效条件满足，没有和互斥属性叠出意外结果
- [ ] `ComponentSize` 的 `onBreakpointChange` 没有修改该 `GridRow` 的 `padding` / `margin`
- [ ] 监听了媒体查询或窗口尺寸时，离开页面会解除监听
- [ ] 预览器里看过不同宽度或方向；目标设备上做过至少一种会改变窗口宽度的操作
- [ ] 代码里没有本次未核对的 API、版本号或命令

---

## 相关资源

布局怎么分工：

- [布局概述](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-layout-overview)：自适应与响应式的差别，以及七种自适应能力落在哪些容器上
- [自适应布局](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-adaptive-layout)：拉伸、均分、占比、缩放、延伸、隐藏、折行
- [响应式布局](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-responsive-layout)：横向/纵向断点、媒体查询、栅格断点
- [页面布局场景](https://developer.huawei.com/consumer/cn/doc/doccenter-multi-device/bpta-multi-device-page-layout)：列表、网格和侧栏在 sm / md / lg 下的一种做法
- [组件布局场景](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-component-layout)：`List`、`Grid`、`GridRow` / `GridCol`、`SideBarContainer` 等响应式组件

API：

- [栅格布局（GridRow/GridCol）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-grid-layout)
- [GridRow](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridrow)
- [GridCol](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-gridcol)
- [WidthBreakpoint 与 HeightBreakpoint](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-appendix-enums)
- [UIContext.getWindowWidthBreakpoint / getMediaQuery](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-uicontext)
- [@Env：环境变量](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-env-system-property)
- [Flex](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-flex)
- [尺寸设置（layoutWeight）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-size)
- [布局约束（aspectRatio、displayPriority）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-layout-constraints)
- [List](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list)

预览：

- [查看 ArkUI 预览效果](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-arkui)
- [使用多设备预览器](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-use)
