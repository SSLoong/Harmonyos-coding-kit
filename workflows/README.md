# 工作流目录

**鸿蒙（HarmonyOS / ArkTS / ArkUI）AI 协作的端到端工作流文档**

本目录存放完整工作流：从场景说明、步骤、给编码 Agent 的提示，到验证和验收。

| 工作流 | 说明 |
|--------|------|
| [ArkUI 多设备自适应布局](./arkui-adaptive-layout.md) | 面向 AI 辅助完成 ArkUI 多设备自适应布局，覆盖断点、栅格、自适应/响应式能力、上下文、验证和验收 |
| [ArkTS 状态管理 V1 与 V2 的选用与混用边界](./arkts-state-management-v1-v2.md) | 面向 AI 辅助处理 ArkTS 状态管理，覆盖 V1/V2 版本判断、装饰器对照、混用规则、给 Agent 的提示和验收 |
| [ArkUI 组件导航（Navigation）与系统路由表](./arkui-navigation-routing.md) | 面向 AI 辅助从 `@ohos.router` 切换到 `Navigation`，或新页面接入系统路由表；覆盖栈操作对照、生命周期迁移、给 Agent 的提示和验收 |
| [UIAbility 生命周期与 Want：冷启动、热启动、onNewWant 与页面路由边界](./uiability-lifecycle-want.md) | 面向 AI 辅助处理 UIAbility 生命周期与 Want 启动参数，覆盖 launchType、冷/热启动与 onNewWant、和 Navigation 的边界、给 Agent 的提示和验收 |
| [ArkTS 多线程并发：TaskPool、Worker 与 @Sendable 的选用边界](./arkts-concurrency-taskpool-worker.md) | 面向 AI 辅助处理 ArkTS 多线程并发，覆盖 TaskPool/Worker 选型、@Concurrent/@Sendable 约束、给 Agent 的提示和验收 |
| [Stage 模型模块化：HAP、HSP 与 HAR 的选型与依赖边界](./stage-modularization-hap-hsp-har.md) | 面向 AI 辅助处理 Stage 模型模块化，覆盖 HAP/HSP/HAR 选型、依赖与资源红线、版本能力边界、给 Agent 的提示和验收 |
| [应用数据持久化：PersistentStorage、Preferences、键值型数据库与关系型数据库的选用边界](./data-persistence-preferences-kv-rdb.md) | 面向 AI 辅助处理应用数据持久化，覆盖 PersistentStorage / Preferences / KV-Store / RDB 选型、落盘与线程进程边界、给 Agent 的提示和验收 |
| [ArkUI 长列表渲染与组件复用：ForEach、LazyForEach、Repeat 与 @Reusable / @ReusableV2 的选用边界](./arkui-list-rendering-reuse.md) | 面向 AI 辅助处理 ArkUI 长列表，覆盖 ForEach / LazyForEach / Repeat 选型、@Reusable / @ReusableV2 边界、给 Agent 的提示和验收 |
| [HarmonyOS 应用权限申请：system_grant 与 user_grant](./app-permissions-system-user-grant.md) | 面向 AI 辅助处理应用权限，覆盖 module.json5 声明、checkAccessToken / requestPermissionsFromUser、拒绝后设置引导与 requestPermissionOnSetting、给 Agent 的提示和验收 |
| [应用文件访问：应用沙箱目录、用户文件与 FilePicker / PhotoViewPicker 选用边界](./file-access-sandbox-user-files-pickers.md) | 面向 AI 辅助处理应用与用户文件访问，覆盖沙箱目录、Picker 选型、URI 与持久化授权、给 Agent 的提示和验收 |
| [HarmonyOS 后台任务管理：短时、长时、延迟任务与代理提醒](./background-tasks-transient-continuous-deferred-reminder.md) | 面向 AI 辅助处理后台任务，覆盖 Transient / Continuous / WorkScheduler / Agent Reminder 选型、配额与生命周期、给 Agent 的提示和验收 |
| [HarmonyOS 自动化测试与验收：Local Test、Instrument Test、Mock 与 UITest](./testing-hypium-local-instrument-uitest.md) | 面向 AI 辅助处理自动化测试，覆盖 Local / Instrument / Mock / UITest 分层选型、CLI 与 Linux 限制、给 Agent 的提示和验收 |
| [服务卡片 Form Kit：ArkTS 卡片生命周期、刷新与点击跳转边界](./form-kit-arkts-widget.md) | 面向 AI 辅助开发服务卡片，覆盖动态 / 静态 / 互动卡片、FormExtensionAbility 生命周期、主动与被动刷新、router / message / call 边界、给 Agent 的提示和验收 |
| [ArkWeb：原生与前端双向通信、资源拦截与安全边界](./arkweb-jsbridge-intercept-security.md) | 面向 AI 辅助开发 ArkWeb 混合页，覆盖 runJavaScript / JSBridge / WebMessagePorts、onInterceptRequest、setUrlTrustList 与安全红线、返回键协作、给 Agent 的提示和验收 |

欢迎通过 Issue 提议下一个场景。
