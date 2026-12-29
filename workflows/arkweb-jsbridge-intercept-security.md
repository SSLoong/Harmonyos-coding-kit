# ArkWeb：原生与前端双向通信、资源拦截与安全边界

## 目标

在 AI 辅助开发 HarmonyOS 混合页（ArkWeb / Web 组件）时，先分清三件事：

1. Web 组件负责网页渲染与浏览历史；与原生 ArkTS 的交互走 `runJavaScript` / JSBridge / WebMessagePorts，不要和 UIAbility Want 或 Navigation 页面栈混为一谈。
2. 资源拦截（`onInterceptRequest`）可以自定义响应，但加载本地文件时必须校验 URL，防止路径穿越。
3. 安全边界以华为《ArkWeb 组件安全开发》为准：`setUrlTrustList`、JSBridge 的 `permission` 白名单、`mixedMode`、SSL 错误处理、发布包关闭调试，缺一不可。

本文给出选型、双向通信、拦截、安全红线、返回键协作，以及给编码 Agent 的提示词和验收。事实以华为 ArkWeb（`@kit.ArkWeb`）官方文档为准；项目目标 API 版本不同时，以该版本官方文档复核。

## 适用场景

| 场景 | 先判断什么 |
|------|------------|
| 纯展示外链、隐私协议、帮助页 | 是否只需加载可信 URL；是否声明 `ohos.permission.INTERNET`；是否需要 JSBridge |
| 混合页：H5 调原生能力（定位、支付、分享等） | 用 `javaScriptProxy` / `registerJavaScriptProxy`，还是 WebMessagePorts；`permission` 白名单 |
| 离线包 / 本地 rawfile / 沙箱资源 | `onInterceptRequest` 自定义响应；URL 与路径校验；跨域目录是否最小化 |
| 应用侧主动改 H5 DOM 或调前端函数 | `runJavaScript` / `runJavaScriptExt`，通常在 `onPageEnd` 之后 |
| 返回键直接退出整页，或卡在 Web 历史栈 | `accessBackward` / `backward` 与 `onBackPress` / Navigation 的协作 |
| 编码 Agent 把任意域名加入白名单，或在 SSL 错误时默认放行 | 安全最佳实践红线，见下文 Step 4 |

不在本文展开：UIAbility 冷启动与 Want 见 [UIAbility 生命周期与 Want](./uiability-lifecycle-want.md)；应用内页面栈见 [Navigation 与系统路由表](./arkui-navigation-routing.md)；权限声明与动态申请见 [应用权限申请](./app-permissions-system-user-grant.md)。

## 步骤

### Step 1: 选型与前置确认

先按页面来源和交互强度选型，再写代码：

| 需求 | 优先方案 | 前置条件 |
|------|----------|----------|
| 只展示在线可信页 | `Web` + `loadUrl` / 初始 `src` | `module.json5` 声明 `ohos.permission.INTERNET` |
| 只展示本地静态 HTML | `$rawfile` 或拦截后的自定义响应 | 本地加载一般不需要 INTERNET；涉及网络子资源仍需声明 |
| H5 调少量原生方法，且希望有返回值 | JSBridge（`javaScriptProxy` / `registerJavaScriptProxy`） | `javaScriptAccess(true)`；配置 `permission` |
| 高频双向消息、结构化数据通道 | `createWebMessagePorts` | 在 `onPageEnd` 等页面就绪后建端口；用完 `close()` |
| 应用侧驱动前端逻辑 | `runJavaScript` / `runJavaScriptExt` | 通常在 `onPageEnd` 之后调用，避免页面未就绪 |

模块导入：

```typescript
import { webview } from '@kit.ArkWeb';
```

在线网页必须在模块的 `module.json5` 中声明网络权限（system_grant，无需运行时弹窗，但缺了会导致在线页白屏）：

```json5
"requestPermissions": [
  {
    "name": "ohos.permission.INTERNET"
  }
]
```

官方加载说明还指出：Web 组件创建后若要换页，应调用 `controller.loadUrl()`，不要指望用状态变量动态改 `src`。

### Step 2: 原生与前端双向通信的三种机制

#### 2.1 应用侧调前端：`runJavaScript` / `runJavaScriptExt`

- `WebviewController.runJavaScript()`、`runJavaScriptExt()`（API 10+）在当前页面上下文异步执行脚本，并通过回调或 Promise 拿到结果。
- 官方与安全实践均强调：通常在 `loadUrl` 完成之后、例如 `onPageEnd` 中调用，避免页面未就绪。
- 若脚本字符串来自外部可控输入（例如 Want 参数），加载前必须过滤或白名单校验，防止 XSS；不要把不可信字符串直接拼进 `runJavaScript`。
- 不要在 JSBridge 暴露的对象里再提供「任意执行脚本」一类接口。

#### 2.2 前端调应用侧（JSBridge）

官方给出两种注册方式，都必须配合 `deleteJavaScriptRegister()` 注销，防止内存泄漏：

| 方式 | 何时注册 | 生效时机 | 对象数量 |
|------|----------|----------|----------|
| `javaScriptProxy()` | Web 组件初始化时（属性链） | 随组件初始化注入 | 只支持注册一个对象；多对象改用 `registerJavaScriptProxy` |
| `registerJavaScriptProxy()` | 初始化完成后，由 `WebviewController` 调用 | 下次加载或调用 `refresh()` 后生效 | 可注册多个对象 |

要点：

- `methodList`：同步方法；`asyncMethodList`（API 12+）：异步方法。同步与异步列表不可同时为空。同一方法若两边都注册，默认按异步调用。异步方法无法拿到返回值，也不保证执行顺序。
- `permission`（API 12+）：JSON 字符串，配置 `javascriptProxyPermission`，可在对象级与方法级设置 `urlPermissionList` / `methodList`。`scheme` 与 `host` 不可为空；`host` 不支持通配符，须写完整 host。方法级白名单最终是对象级与方法级的交集。
- 注销：`deleteJavaScriptRegister(name)`；删除后需再次加载或 `refresh()` 才对页面生效。
- 安全实践要求：调用方白名单统一走 `permission`，不要在 `onPageBegin()` 里手写白名单；遵循最小权限，不向前端暴露调试或内部接口。

#### 2.3 双向数据通道：WebMessagePorts

典型流程（官方示例与 FAQ）：

1. 在页面就绪后（如 `onPageEnd`）调用 `createWebMessagePorts()` 得到端口对。
2. 应用侧在保留的端口上注册 `onMessageEvent()`（或扩展接口 `onMessageEventExt`）。
3. 通过 `postMessage('__init_port__', [ports[0]], targetOrigin)` 把另一端交给前端；前端监听对应 message 事件并保存端口。
4. 双方用 `postMessageEvent()` / `onMessageEvent()` 收发。对象类消息需自行序列化（例如 `JSON.stringify` / `JSON.parse`）。
5. 不再使用或组件销毁前调用端口的 `close()` 关闭。

安全边界：`postMessage` 的 `targetOrigin` 应指向可信业务源，不要默认写成 `'*'`（安全最佳实践明确要求使用白名单中的 URL）。扩展协议（`createWebMessagePorts(true)` + `postMessageEventExt` / `onMessageEventExt`）从 API 10 起支持更丰富类型，按目标版本文档选用。

选型建议：

| 需求 | 优先考虑 |
|------|----------|
| H5 调几个原生方法，需要同步返回值 | JSBridge 同步 `methodList` |
| 耗时原生任务，H5 不阻塞等待返回值 | JSBridge `asyncMethodList` |
| 持续双向推送、事件流、结构化消息 | WebMessagePorts |
| 应用侧偶尔改 DOM / 调已有前端函数 | `runJavaScript` / `runJavaScriptExt` |

### Step 3: 请求拦截与自定义响应

用 `onInterceptRequest()` 在加载 URL 前拦截。返回 `WebResourceResponse` 则按自定义响应加载；返回 `null` 则交回内核按原方式加载。

构造响应时常用接口：

| 接口 | 作用 |
|------|------|
| `setResponseData` | 响应体（string / 文件句柄 / `$rawfile` Resource / ArrayBuffer 等） |
| `setResponseEncoding` | 编码，如 `utf-8` |
| `setResponseMimeType` | MIME 类型；自定义响应时必须设置，否则资源可能加载失败 |
| `setResponseCode` / `setReasonMessage` | 状态码与原因短语 |
| `setResponseHeader` | 响应头 |
| `setResponseIsReady` | 数据是否就绪；异步场景先 `false`，准备好后再设数据并 `true` |

官方还说明：`onInterceptRequest` 无法读取 POST Body，也不支持分片 buffer 获取；这类场景需改用 `WebSchemeHandler` 等能力，按业务与 API 版本核对。

安全边界（官方最佳实践原文要求）：

- 通过 `getRequestUrl()` 打开本地文件时，必须限制在可信路径前缀内，并检查是否包含路径遍历符号 `../`。
- 目录穿越一旦被利用，可能导致敏感文件被读，甚至带来更严重后果。
- 不需要拦截的请求返回 `null`，不要误把所有请求都换成空响应。

本地离线包常见做法：用自定义 `https://` 业务域名作为入口，在拦截回调里映射到 `$rawfile`，以规避 file/resource 协议的跨域限制。若改用 `setPathAllowingUniversalAccess()` 放宽本地目录跨域，务必最小化目录范围，且目录中不得存放用户数据、cookie、token 等敏感资源。

### Step 4: 安全与权限红线

依据华为《ArkWeb 组件安全开发》与相关 API，编码时固定遵守：

| 红线 | 正确做法 | 不要做的事 |
|------|----------|------------|
| 加载范围 | `setUrlTrustList()`，JSON 中配置 `UrlPermissionList`（scheme / host / port / path） | 允许加载任意来源；把公共 CDN 等非业务专属域名加入白名单 |
| JSBridge 调用方校验 | `javaScriptProxy` / `registerJavaScriptProxy` 的 `permission`（`javascriptProxyPermission` 的对象级 / 方法级 `urlPermissionList` / `methodList`） | 在 `onPageBegin()` 手写白名单；用 `getUrl` / `getOriginalUrl` 做调用方校验（官方建议在 Proxy 内用 `getLastJavascriptProxyCallingFrameUrl`） |
| 最小权限 | 只注册业务必需方法 | 把调试接口、内部 SQL / 文件系统接口暴露给前端 |
| 混合内容 | 保持默认 `mixedMode(MixedMode.None)` | 正式逻辑写成 `MixedMode.All`；调试临时放开后忘记改回 |
| SSL | `onSslErrorEvent()` 通知后，默认取消加载；确需继续须先显式校验或向用户说明 | 错误发生时无条件 `handleConfirm()` 放行（浏览器类应用除外，且须明确告知风险） |
| 调试开关 | 正式发布包 `setWebDebuggingAccess(false)`（默认即为关闭） | Release 包保持调试开启 |
| 本地跨域目录 | 最小化 `setPathAllowingUniversalAccess` 目录，且无敏感文件 | 把整个沙箱或含 token 的目录放开 |
| 脚本注入 | 外部可控脚本先过滤再 `runJavaScript` | 把 Want / 网络回包原样拼进脚本 |

`setUrlTrustList` 从 API 12 起支持；空字符串会取消白名单并允许访问所有 URL，业务混合页不要误用为空。多次调用以最后一次为准（覆盖写）。

### Step 5: 导航返回与生命周期协作

Web 有自己的历史栈，和 ArkUI `Navigation` / 系统返回键不是同一层：

| 能力 | 作用 |
|------|------|
| `accessBackward()` | 当前页是否还能后退 |
| `backward()` | 按历史栈后退一页，通常与 `accessBackward` 搭配 |
| `onBackPress`（`@Entry` 页） | 拦截侧滑 / 返回：有 Web 历史则 `backward()` 并返回 `true`；否则返回 `false` 交给上层 |
| Navigation / `NavPathStack` | Web 所在 `NavDestination` 的页面级返回；Web 历史耗尽后再 `pop` |

常见坑：

1. 不拦截返回键 → 用户在 H5 内多级跳转后一按返回直接退出整个原生页。
2. 只拦截却从不 `backward` → 用户卡在 Web 历史栈，或永远出不了混合页。
3. 在 Navigation 子页里只写 `onBackPress` 却忽略 `NavPathStack` → 子页与宿主返回行为不一致；FAQ 场景下可用 WebMessagePorts 通知应用侧 `pop`。
4. 首次加载时不当调用 `setCustomUserAgent` 可能导致历史节点异常，`accessBackward` 一直为 `false`；官方建议在 `loadUrl` 前设置 UA。

与已有工作流的分工：跨 Ability 拉起仍走 Want；同 Ability 内原生页跳转仍走 Navigation；只有「当前 Web 文档历史」走 `backward`。

### Step 6: 给编码 Agent 的汇总提示词与验收

把下面提示词连同工程的 API 版本、`module.json5`、目标 URL 列表和现有 Web 页面一起交给编码 Agent。

```text
任务：为 HarmonyOS 应用实现或修改 ArkWeb（Web 组件）混合页：双向通信、资源拦截与安全边界。先判断场景，再改代码。

必须遵守：
1. 先读目标 API 版本、module.json5 的 requestPermissions、现有 Web / WebviewController 代码。不要编造未在官方文档出现的 API、字段或权限。
2. 模块导入使用 import { webview } from '@kit.ArkWeb'。在线网页必须声明 ohos.permission.INTERNET。
3. 通信选型：
   - 应用→前端：runJavaScript / runJavaScriptExt，通常在 onPageEnd 之后；外部可控脚本先过滤。
   - 前端→应用：javaScriptProxy（初始化时，单对象）或 registerJavaScriptProxy（初始化后，需下次加载或 refresh 生效）；配置 asyncMethodList；必须用 deleteJavaScriptRegister 注销防泄漏。
   - 双向通道：createWebMessagePorts → postMessage('__init_port__', [ports[0]], targetOrigin) → onMessageEvent / postMessageEvent；对象序列化；用完 close()。
4. JSBridge 调用方白名单必须用 permission（javascriptProxyPermission 的 urlPermissionList / methodList），不要在 onPageBegin 手写白名单；最小权限，不暴露调试/内部接口。
5. onInterceptRequest 返回 WebResourceResponse（setResponseData / Encoding / MimeType / Code / Header）；不拦截返回 null。加载本地文件必须校验 URL 前缀并禁止 ../。
6. 安全红线：setUrlTrustList 只含可信业务域名；mixedMode 默认 None，避免 All；onSslErrorEvent 不要默认放行；Release 关闭 setWebDebuggingAccess；控制敏感目录跨域。
7. 返回键：accessBackward / backward 与 onBackPress、Navigation 协作，避免直接退出整页或卡死在 Web 历史。
8. 区分能力边界：模型能否写出代码、编码 Agent 能否改工程并运行检查、系统默认权限（如 INTERNET 为 system_grant）、哪些操作须人确认（上架合规、正式包调试开关、真机 SSL/证书场景、跨应用拉起）。不要把「须人确认」写成 Agent 不能自主改代码。涉及签名、商店策略、用户授权类权限时列出待确认项，但继续完成可自动完成的代码与配置修改。

回传自检表（必须逐条回答）：
- 场景是纯展示、JSBridge 混合，还是离线包拦截？
- 是否声明 INTERNET？javaScriptAccess 是否开启？
- 三种通信机制分别用了哪些？注册/注销/端口 close 是否成对？
- permission / setUrlTrustList 的实际 JSON 是什么？是否含公共 CDN？
- onInterceptRequest 是否校验路径与 ../？未拦截是否返回 null？
- mixedMode、SSL、调试开关、跨域目录如何处理？
- 返回键与 Navigation 的协作说明是什么？
- 哪些结论依赖 API 版本，依据是哪篇官方文档？
```

#### 验证步骤

1. 编译通过；在线场景确认 `ohos.permission.INTERNET` 已打包进模块。
2. 打开可信业务 URL，确认可加载；故意加载白名单外域名，确认被 `setUrlTrustList` 拦截。
3. 若用 JSBridge：从白名单页调用应成功；从非白名单源或未授权方法应被拦截；注销并 `refresh` 后确认对象不可再调。
4. 若用 WebMessagePorts：双方收发字符串与 JSON；组件销毁或离开页面后端口已 `close`。
5. 若用拦截：自定义 MIME 资源可显示；带 `../` 或越权路径的本地 URL 不得返回敏感文件；不相关请求仍走内核（返回 `null`）。
6. 返回键：Web 有历史时逐级 `backward`；历史耗尽后再退出原生页或 `NavPathStack.pop`。
7. Release 构建确认未开启 Web 调试；`mixedMode` 非调试场景为 `None`；SSL 错误路径未默认放行。

## 验收

- [ ] 已按场景选型（纯展示 / JSBridge / MessagePorts / 拦截），并声明了所需的 `INTERNET` 等权限
- [ ] `runJavaScript` / JSBridge / WebMessagePorts 的注册、生效时机、注销与 `close` 成对，且未编造 API
- [ ] JSBridge 使用 `permission` 白名单，未在 `onPageBegin` 手写调用方校验，未暴露调试/内部接口
- [ ] `onInterceptRequest` 自定义响应字段完整；本地文件路径已防 `../`；不拦截返回 `null`
- [ ] `setUrlTrustList` 仅含可信业务域名；`mixedMode`、SSL、调试开关、跨域目录符合安全最佳实践
- [ ] 返回键与 Web 历史、`Navigation` 边界清晰，无「一键退出整页」或「卡死在 H5」的默认行为
- [ ] Agent 回传了自检表，并附上实际改动的配置、白名单 JSON 与回调

## 相关资源

- [使用Web组件加载页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-Guides/web-page-loading-with-web-components)
- [前端页面调用应用侧函数](https://developer.huawei.com/consumer/cn/doc/harmonyOS-guides/web-in-page-app-function-invoking)
- [应用侧调用前端页面函数](https://developer.huawei.com/consumer/cn/doc/harmonyOS-guides/web-in-app-frontend-page-function-invoking)
- [建立应用侧与前端页面数据通道](https://developer.huawei.com/consumer/cn/doc/harmonyOS-GUIDES/web-app-page-data-channel)
- [自定义页面请求响应](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/web-resource-interception-request-mgmt)
- [解决Web组件本地资源跨域问题](https://developer.huawei.com/consumer/cn/doc/harmonyOS-guides/web-cross-origin)
- [ArkWeb组件安全开发](https://developer.huawei.com/consumer/cn/doc/doccenter-app-security/bpta-arkweb-component-security)
- [WebviewController](https://developer.huawei.com/consumer/cn/doc/harmonyOS-references/arkts-apis-webview-webviewcontroller)
- [Web 组件属性](https://developer.huawei.com/consumer/cn/doc/HarmonyOS-references/arkts-basic-components-web-attributes)
- [Web 组件事件](https://developer.huawei.com/consumer/cn/doc/HarmonyOS-references/arkts-basic-components-web-events)
- [WebMessagePort](https://developer.huawei.com/consumer/cn/doc/harmonyOS-references/arkts-apis-webview-webmessageport)
- [WebResourceResponse](https://developer.huawei.com/consumer/cn/doc/HarmonyOS-references/arkts-basic-components-web-webresourceresponse)

交叉：

- [UIAbility 生命周期与 Want](./uiability-lifecycle-want.md)：跨 Ability 启动与本页 Web 历史的边界
- [ArkUI 组件导航（Navigation）与系统路由表](./arkui-navigation-routing.md)：原生页栈与 Web `backward` 的协作
- [HarmonyOS 应用权限申请](./app-permissions-system-user-grant.md)：`INTERNET` 等声明与 user_grant 权限
