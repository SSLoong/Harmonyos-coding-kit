# 服务卡片 Form Kit：ArkTS 卡片生命周期、刷新与点击跳转边界

## 目标

在 AI 辅助开发 HarmonyOS 服务卡片时，先分清三件事：

1. 卡片由 **FormExtensionAbility** 提供，不是普通页面，也不能按 UIAbility 常驻进程来设计。
2. 卡片内容更新靠提供方推送数据（`updateForm`），刷新触发方式分为主动刷新和被动刷新，并且受可见性、配额和 API 版本约束。
3. 卡片上的点击交互，动态卡片走 `postCardAction`，静态卡片走 `FormLink`；`router`、`message`、`call` 的落点不同，不能和页面内 `Navigation` 混为一谈。

本文给出选型、配置、生命周期、刷新、点击事件，以及给编码 Agent 的提示词和验收。事实以华为 Form Kit 官方文档为准；项目目标 API 版本不同时，以该版本官方文档复核。

## 适用场景

| 场景 | 先判断什么 |
|------|------------|
| 新建桌面服务卡片，或给已有应用补一张 ArkTS 卡片 | 卡片类型（动态 / 静态 / 互动）、`form_config.json`、FormExtensionAbility 注册 |
| 卡片数据不更新，或更新过于频繁 | 主动刷新还是定时 / 定点 / 下次刷新，卡片是否可见，是否开了代理刷新 |
| 点击卡片要打开应用页面、在卡片内刷新，或在后台执行方法 | `router` / `message` / `call`，以及目标 UIAbility 的 `launchType` 和后台权限 |
| 编码 Agent 把卡片当成普通 ArkUI 页面，或在 FormExtensionAbility 里做长任务 | 卡片 UI 能力约束，以及 FormExtensionAbility 约 10 秒后退出的限制 |

不在本文展开：UIAbility 冷启动、热启动和 `onNewWant` 见 [UIAbility 生命周期与 Want](./uiability-lifecycle-want.md)；应用内页面栈见 [Navigation 与系统路由表](./arkui-navigation-routing.md)；短时、长时、延迟任务见 [后台任务管理](./background-tasks-transient-continuous-deferred-reminder.md)。

## 步骤

### Step 1: 确认卡片类型、提供方和 API 版本

官方将 ArkTS 卡片分为三类：

| 类型 | 官方概括的能力 | 交互入口 |
|------|----------------|----------|
| 静态卡片 | 仅支持 UI 组件和布局；渲染完成后，使用方用最后一帧作为静态图片显示，渲染实例释放运行资源。频繁刷新会反复创建和销毁运行资源，增加功耗 | `FormLink` |
| 动态卡片 | 在 UI 与布局之外，支持通用事件和自定义动效 | `postCardAction` |
| 互动卡片 | 从 API version 20 开始支持，在动态卡片基础上额外支持破框动效 | 以互动卡片文档为准 |

`form_config.json` 的 `isDynamic` 仅对 ArkTS 卡片生效：`true` 为动态卡片，`false` 为静态卡片，缺省为 `true`。

角色不要混用：

- **卡片提供方**：提供卡片的应用，实现 FormExtensionAbility，负责返回和更新卡片数据。
- **卡片使用方**：显示卡片的一方，例如桌面。
- **卡片管理服务**：管理已添加卡片，提供 `formProvider` 接口，并处理周期性刷新。

先记录项目的 `compatibleSdkVersion` / `targetSdkVersion`。下文标了起始版本的能力，低于该版本时不要让 Agent 直接生成对应调用。

### Step 2: 注册 FormExtensionAbility 与 form_config.json

在模块的 `module.json5` 里，于 `extensionAbilities` 声明 FormExtensionAbility：`type` 为 `"form"`，`metadata` 中固定名称 `ohos.extension.form`，`resource` 指向卡片配置，例如 `"$profile:form_config"`。对应文件是 `resources/base/profile/form_config.json`。

和本次主题直接相关的配置：

| 字段 | 要点 |
|------|------|
| `forms` | 应用的全部卡片配置，最多 16 个，超过则保留前 16 个 |
| `name` | 卡片名称，最大 127 字节；不建议引用资源文件 |
| `src` | ArkTS 卡片须包含文件后缀，例如 `"./ets/widget/pages/WidgetCard.ets"` |
| `uiSyntax` | `arkts` 或 `hml`；缺省为 `hml`。ArkTS 卡片应显式写成 `arkts` |
| `isDefault` | 每个应用有且只有一个默认卡片 |
| `supportDimensions` / `defaultDimension` | 默认尺寸必须落在支持的规格列表中 |
| `updateEnabled` | 是否支持周期性刷新（定时和定点） |
| `updateDuration` | 定时刷新周期，单位为 30 分钟。`0` 表示该参数不生效；正整数 N 表示 30×N 分钟。缺省为 0 |
| `scheduledUpdateTime` | 定点刷新时刻，24 小时制，精确到分钟，例如 `"10:30"` |
| `isDynamic` | 动态 / 静态卡片，缺省 `true` |
| `dataProxyEnabled` | 是否支持卡片代理刷新。从 API version 12 开始支持该字段，缺省 `false` |

卡片五元组是 `bundleName`、`moduleName`、`abilityName`、`formName`、`formDimension`。官方说明：五元组不建议用资源文件导入；应用升级后若五元组改变，系统中对应卡片会被删除。

`updateDuration` 的优先级高于 `scheduledUpdateTime`。两者同时配置且 `updateDuration` 不为 0 时，定时刷新优先，定点刷新不执行。要做定点刷新，需将 `updateDuration` 配为 0。

### Step 3: FormExtensionAbility 生命周期，以及它和 UIAbility 的边界

创建 ArkTS 卡片需要实现 FormExtensionAbility 的生命周期。和日常开发最相关的回调：

| 回调 | 何时触发 | 提供方要做什么 |
|------|----------|----------------|
| `onAddForm(want)` | 使用方创建卡片 | 返回 `formBindingData.FormBindingData`。可通过 `want.parameters` 和 `formInfo.FormParam` 取卡片信息 |
| `onUpdateForm(formId)` | 定时、定点，或使用方主动请求更新 | 若支持这些更新，重写该方法，并用 `formProvider.updateForm` 推送数据 |
| `onFormEvent(formId, message)` | 卡片的 `message` 事件 | 处理事件，需要时再 `updateForm` |
| `onRemoveForm(formId)` | 卡片实例被删除 | 删除该实例此前持久化的数据 |
| `onCastToNormalForm(formId)` | 临时卡片转为常态卡片 | 官方示例注明当前卡片使用方不涉及该场景，无需实现 |
| `onChangeFormVisibility` | 使用方通知可见或不可见 | 官方注明仅系统应用生效 |
| `onConfigurationUpdate` | FormExtensionAbility 存活期间系统配置变化 | 不要假设该进程会一直存活 |
| `onAcquireFormState` | 使用方查询卡片状态 | 默认返回 `formInfo.FormState.READY` |

进程边界：

- FormExtensionAbility **不能常驻后台**。生命周期调度完成后会继续存在 10 秒；若 10 秒内没有新的生命周期回调，进程自动退出。
- 可能超过 10 秒的业务，官方建议拉起主应用处理，处理完成后再用 `updateForm` 通知卡片刷新。
- 不要在这些回调里按 UIAbility 的前后台模型安排长任务。长时任务的申请条件见后台任务工作流，不要把“卡片回调里顺便跑完”当成方案。

卡片 UI 也不等于应用页面。ArkTS 卡片的 UI 运行在系统公共的 FRS 进程，并显示在使用方（一般为桌面）中。官方约束包括：

- 仅支持基于 ArkUI 开发卡片，暂不支持跨平台开发。
- 只能导入标明“支持在ArkTS卡片中使用”的模块。
- 支持导入 HAR，不支持导入 HSP。
- 不支持 native 语言，不支持加载 native so。
- 卡片内不支持左右滑动的控件。
- 不支持 `setTimeout`，不支持极速预览、断点调试和 Hot Reload。

因此 Agent 不能把应用页面里的网络库、HSP 依赖或定时器原样搬进卡片页面。

### Step 4: 刷新：主动刷新与被动刷新

刷新概述：使用方和提供方都可以主动触发刷新；卡片管理服务也会按开发者声明的定时信息通知提供方刷新。无论哪种方式，都由**提供方推送**要刷新的数据。卡片通过 `postCardAction` 把数据交给提供方，提供方通过 `updateForm` 把数据交给卡片。

#### 主动刷新

- 提供方可用 `formProvider.updateForm` 主动刷新，官方推荐与 `onFormEvent`、`onUpdateForm`、`onAddForm` 搭配。
- 典型路径：卡片按钮点击后 `postCardAction` 发送 `message`，进入 `onFormEvent`，再 `updateForm`。
- 从 API version 22 开始，提供方可在**应用主进程的 UIAbility 中**调用 `reloadForms` 或 `reloadAllForms`，通知 FormExtension 进程批量更新。这两个接口仅支持在 UIAbility 中调用，不能当成 FormExtensionAbility 内部的通用刷新接口。

#### 被动刷新

定时刷新：

- 在 `form_config.json` 设置 `updateEnabled: true`，并用 `updateDuration` 设置间隔。例如 `updateDuration: 2` 表示 2 个 30 分钟，即 1 小时。
- 也可用 `setFormNextRefreshTime` 指定下一次刷新。官方写明最短刷新时间为 5 分钟。
- 触发后系统调用 `onUpdateForm`，在回调中用 `updateForm` 更新内容。

定时刷新的约束：

1. 每张卡片每天最多通过定时方式触发刷新 50 次。`updateDuration` 和 `setFormNextRefreshTime` 都计入该配额。达到 50 次后，当天不能再通过定时方式刷新，次数在每天 0 点重置。
2. 定时刷新共用同一个计时器，第一次刷新最多有 30 分钟偏差。
3. 仅在卡片可见时触发。不可见时只记录刷新动作和数据，待可见时再刷新布局。
4. API 版本 26.0.0 之前，使能卡片代理刷新时，定时刷新和下次刷新不生效。从 API 版本 26.0.0 开始，代理刷新、定时刷新和下次刷新可以同时生效。

定点刷新：

- 单定点：`scheduledUpdateTime`，例如每天 10:30。
- 多定点：`multiScheduledUpdateTime`，例如 `"11:30,16:30"`，最多 24 个时间。
- 同时配置单定点和多定点时，多定点生效，单定点不生效。官方建议为向前兼容保留 `scheduledUpdateTime`，不要直接删除。
- 定点刷新同样只在卡片可见时触发；不可见时记录，待可见时再刷新布局。

条件刷新：

- 从 API 版本 26.0.0 开始，可在 `conditionUpdate` 中配置 `"network"`，在网络变化时调用 `onUpdateForm`。
- 仅从无网络到有网络时触发。网络之间切换，或从有网到无网，不会触发。
- 无网判定要求网络连续断开十分钟，之后再次联网才触发，以减少频繁开关网络导致的进程启动。

选型建议：

| 需求 | 优先考虑 |
|------|----------|
| 用户在应用内改了数据，希望桌面卡片马上更新 | 提供方主动 `updateForm`；多张卡片且 API version 22+ 时，可在 UIAbility 中批量 `reloadForms` / `reloadAllForms` |
| 用户点击卡片上的刷新按钮 | `message` → `onFormEvent` → `updateForm` |
| 按小时级周期更新，且能接受配额和可见性限制 | `updateEnabled` + `updateDuration` |
| 每天固定时刻更新 | `scheduledUpdateTime` 或 `multiScheduledUpdateTime`，并把 `updateDuration` 设为 0 |
| 断网恢复后再更新 | API 版本 26.0.0+ 的 `conditionUpdate: ["network"]` |

不要把后台任务的调度周期直接写成卡片刷新周期。两者的进程、配额和触发条件不同。

### Step 5: 点击跳转与事件：router、message、call

动态卡片用 `postCardAction`，仅在卡片中可以调用。概述写明：仅在卡片控件的点击事件中可以调用。API 参考写明 `postCardAction` 从 API version 9 开始支持，并支持在 ArkTS 卡片中使用。

| action | 落点 | 关键约束 |
|--------|------|----------|
| `router` | 跳转到提供方应用的指定 UIAbility | 只允许在点击事件中触发。用于打开应用页面，不是应用内 `Navigation` 跳转 |
| `message` | 拉起 FormExtensionAbility，回调 `onFormEvent` | 用于卡片内点击后更新卡片内容，不负责把页面切到前台 |
| `call` | 将提供方指定 UIAbility 拉到后台，不调度到前台 | 仅支持 `launchType` 为 singleton 的 UIAbility；提供方需要后台运行权限 `ohos.permission.KEEP_BACKGROUND_RUNNING`；`params.method` 必填，类型为 string，用于触发 UIAbility 中对应方法 |

`call` 示例里，官方注释写明只能跳转到当前应用下的 UIAbility，并与 `module.json5` 中的定义保持一致。

静态卡片使用 `FormLink`。FormLink 组件说明写明支持 `router`、`message` 和 `call` 三种事件，从 API Version 10 开始支持。概述中的静态卡片表格则概括为“仅可以通过 FormLink 组件跳转到指定的 UIAbility”。实现静态卡片交互时，以目标版本的 FormLink 文档核对具体 action，不要只根据概述表格删掉 message 或 call。

和已有工作流的分工：

- `router` 把用户带到某个 UIAbility。进入该 UIAbility 之后的页面栈、返回和路由表，仍由 Navigation 负责。
- 若 UIAbility 已在运行且为 singleton，再次拉起时的 Want 与 `onNewWant` 处理，见 UIAbility 工作流。卡片 `router` 传入的 `params` 需要在目标 Ability 侧按 Want 参数读取，不要假设页面 `Navigation` 会自动收到。
- `call` 只把 UIAbility 拉到后台。若随后要持续播放等后台行为，是否申请长时任务，按后台任务工作流判断，并核对 `ohos.permission.KEEP_BACKGROUND_RUNNING`。权限声明不等于用户已经授权，也不等于系统允许该后台行为。

### Step 6: 给编码 Agent 的汇总提示词与验收

把下面提示词连同工程的 API 版本、`module.json5`、`form_config.json` 和现有 FormExtensionAbility 一起交给编码 Agent。

```text
任务：为 HarmonyOS 应用实现或修改 ArkTS 服务卡片（Form Kit）。先判断卡片类型、刷新方式和点击事件，再改代码。

必须遵守：
1. 先读 module.json5 的 extensionAbilities、form_config.json、目标 API 版本。不要编造未在官方文档出现的字段、回调或权限。
2. 卡片提供方是 FormExtensionAbility，不是普通页面。FormExtensionAbility 不能常驻后台：生命周期调度完成后约 10 秒无新回调即退出。超过约 10 秒的业务放到主应用，完成后再 updateForm。
3. 卡片 UI 只能使用标明支持在 ArkTS 卡片中使用的能力。不要引入 HSP、native so、setTimeout，也不要使用左右滑动控件。
4. 刷新必须由提供方通过 updateForm 推送数据。区分主动刷新与定时 / 定点 / 下次 / 网络条件刷新。写明 updateDuration 的单位是 30 分钟，定时刷新每天每张卡片最多 50 次，且仅在卡片可见时触发。
5. 若配置了 dataProxyEnabled，核对 API 版本：26.0.0 之前定时刷新和下次刷新不生效；从 26.0.0 开始可以同时生效。
6. reloadForms / reloadAllForms 从 API version 22 开始支持，且仅支持在 UIAbility 中调用。
7. 点击事件先选 router / message / call：
   - router：打开提供方 UIAbility 页面；
   - message：进入 onFormEvent，通常用于刷新卡片；
   - call：后台拉起 singleton UIAbility，需要 ohos.permission.KEEP_BACKGROUND_RUNNING，params.method 必填。
8. 动态卡片用 postCardAction，静态卡片用 FormLink。不要把卡片跳转写成 Navigation 页面跳转。
9. 区分能力边界：模型能否写出代码、编码 Agent 能否改工程并运行检查、系统默认是否允许后台运行、哪些权限需要声明或用户授权。不要把“后台运行需要权限或系统允许”写成 Agent 不能自主改代码。涉及签名、上架默认卡片、申请受限权限时，列出需要人确认的事项，但继续完成可自动完成的代码与配置修改。

回传自检表（必须逐条回答）：
- 卡片是动态、静态还是互动？isDynamic 与交互组件是否一致？
- FormExtensionAbility 是否在 extensionAbilities 中以 type=form 注册，metadata 是否为 ohos.extension.form？
- uiSyntax 是否为 arkts？默认卡片是否只有一张？五元组是否会被资源引用或升级改掉？
- 刷新属于哪一类？updateEnabled、updateDuration、scheduledUpdateTime、multiScheduledUpdateTime、dataProxyEnabled、conditionUpdate 的实际取值是什么？
- 是否处理了 onAddForm 返回数据、onUpdateForm / onFormEvent 中的 updateForm、onRemoveForm 清理实例数据？
- 是否有超过 10 秒的逻辑留在 FormExtensionAbility 中？
- 点击事件分别是 router、message 还是 call？call 的目标是否 singleton，是否声明 KEEP_BACKGROUND_RUNNING？
- 与 UIAbility / Want、Navigation、后台任务的边界如何划分？
- 哪些结论依赖 API 版本，依据是哪篇官方文档？
```

#### 验证步骤

1. 编译通过，并确认卡片扩展和 `form_config.json` 被打包进对应模块。
2. 在桌面或卡片使用方添加卡片，确认 `onAddForm` 返回的数据能显示。
3. 删除卡片，确认 `onRemoveForm` 清理了该 formId 的持久化数据。
4. 按所选刷新方式验证：主动 `updateForm`、按钮 `message`、定时或定点。不可见时不要把“没有立刻变”直接判为刷新失败，先确认可见后再看是否补刷。
5. 分别点击 `router`、`message`、`call` 控件：`router` 应进入目标页面；`message` 应进入 `onFormEvent` 且不必把应用拉到前台；`call` 应在后台拉起 singleton UIAbility，而不是默认打开前台页面。
6. 若使用代理刷新、网络条件刷新或批量 reload，用目标 API 版本的设备或文档核对是否生效。

## 验收

- [ ] 已区分动态卡片、静态卡片和互动卡片，交互入口与类型一致
- [ ] FormExtensionAbility 注册、`ohos.extension.form` 与 `form_config.json` 对应正确
- [ ] 没有把 FormExtensionAbility 当成可常驻进程，长耗时逻辑已放到主应用并在完成后 `updateForm`
- [ ] 卡片 UI 未使用官方明确不支持的模块、HSP、native so、`setTimeout` 或左右滑动控件
- [ ] 刷新路径、配额、可见性和 API 版本限制已写进实现说明，没有承诺“到点一定立刻刷新”
- [ ] `router` / `message` / `call` 的落点正确，且没有和 Navigation 页面栈混用
- [ ] `call` 仅指向 singleton UIAbility，并核对了 `ohos.permission.KEEP_BACKGROUND_RUNNING`
- [ ] Agent 回传了自检表，并附上实际改动的配置与回调

## 相关资源

- [ArkTS卡片概述](https://developer.huawei.com/consumer/cn/doc/HarmonyOS-guides/arkts-form-overview)
- [管理ArkTS卡片生命周期](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-ui-widget-lifecycle)
- [配置ArkTS卡片的配置文件](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-ui-widget-configuration)
- [ArkTS卡片页面刷新概述](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-ui-widget-interaction-overview)
- [ArkTS卡片主动刷新](https://developer.huawei.com/consumer/cn/doc/HarmonyOS-guides/arkts-ui-widget-active-refresh)
- [ArkTS卡片被动刷新](https://developer.huawei.com/consumer/cn/doc/HarmonyOS-guides/arkts-ui-widget-passive-refresh)
- [卡片跳转到应用页面（router事件）](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-ui-widget-event-router)
- [卡片拉起应用UIAbility到后台（call事件）](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-ui-widget-event-call)
- [postCardAction](https://developer.huawei.com/consumer/cn/doc/harmonyOS-references/js-apis-postcardaction)
- [FormLink](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-formlink)
