# Harmonyos-coding-kit

**面向鸿蒙（HarmonyOS / ArkTS / ArkUI）开发的 AI 辅助编程实践合集**

> 姊妹仓库：
> - [flutter-ai-coding-kit](https://github.com/SSLoong/flutter-ai-coding-kit) — Flutter + AI 编程工作流合集
> - [ios-ai-coding-kit](https://github.com/SSLoong/ios-ai-coding-kit) — iOS/Swift + AI 编程工作流合集

## 关于本仓库

这是一个**日更维护**的鸿蒙开发实践合集，沉淀与 AI（Cursor、Claude、GPT 等）协作完成 HarmonyOS / ArkTS / ArkUI 开发的工作流、提示词模板与最佳实践。

目录与约定已就绪，已沉淀自适应布局、状态管理、组件导航、UIAbility 生命周期与 Want 启动、多线程并发、工程模块化、应用数据持久化、长列表渲染与组件复用、权限申请、应用文件访问与 Picker 选型、后台任务管理、自动化测试与验收、服务卡片 Form Kit、ArkWeb 混合开发与安全边界等端到端工作流（见下方「工作流」）；提示词、示例和原理文章继续随日更补充。

---

## 目录结构

```
Harmonyos-coding-kit/
├── workflows/          # 完整工作流文档（从场景→步骤→验证）
├── prompts/            # 可复用提示词模板库
├── templates/          # 项目模板与配置示例（如 AGENTS.md）
├── examples/           # 最小示例代码片段
├── docs/               # 原理与最佳实践文章
├── LICENSE             # MIT License
└── README.md           # 本文件
```

---

## 快速开始

1. **浏览 workflows/**：从 [ArkUI 多设备自适应布局](./workflows/arkui-adaptive-layout.md) 开始
2. **复制 prompts/**：拿到可直接使用的提示词片段
3. **套用 templates/**：在项目里配置 AGENTS.md 等协作约定
4. **看 docs/**：理解上下文工程、验证标准前置等核心理念

| 目录 | 说明 | 推荐场景 |
|------|------|----------|
| [workflows/](./workflows/) | 完整工作流文档 | 需要端到端流程指导 |
| [prompts/](./prompts/) | 可复用提示词 | 快速复制粘贴使用 |
| [templates/](./templates/) | 配置模板 | 配置新项目 AI 环境 |
| [examples/](./examples/) | 代码示例 | 学习上下文设计 |
| [docs/](./docs/) | 设计文档 | 深入理解原则 |

---

## 工作流

| 工作流 | 说明 |
|--------|------|
| [ArkUI 多设备自适应布局](./workflows/arkui-adaptive-layout.md) | 断点、栅格、自适应与响应式能力，以及给编码 Agent 的上下文、验证和验收 |
| [ArkTS 状态管理 V1 与 V2 的选用与混用边界](./workflows/arkts-state-management-v1-v2.md) | V1/V2 版本判断、装饰器对照、V1 与 V2 混用规则，以及给编码 Agent 的上下文和验收 |
| [ArkUI 组件导航（Navigation）与系统路由表](./workflows/arkui-navigation-routing.md) | 从 `@ohos.router` 迁到 `Navigation`、系统路由表接入、栈操作与生命周期对照，以及给编码 Agent 的上下文和验收 |
| [UIAbility 生命周期与 Want：冷启动、热启动、onNewWant 与页面路由边界](./workflows/uiability-lifecycle-want.md) | launchType 与生命周期回调、Want 传参与 singleton 复用，以及与 Navigation 的分工，以及给编码 Agent 的上下文和验收 |
| [ArkTS 多线程并发：TaskPool、Worker 与 @Sendable 的选用边界](./workflows/arkts-concurrency-taskpool-worker.md) | TaskPool/Worker 选型、@Concurrent/@Sendable 约束与监听生命周期，以及给编码 Agent 的上下文和验收 |
| [Stage 模型模块化：HAP、HSP 与 HAR 的选型与依赖边界](./workflows/stage-modularization-hap-hsp-har.md) | HAP/HSP/HAR 选型、依赖与资源红线、版本能力边界，以及给编码 Agent 的上下文和验收 |
| [应用数据持久化：PersistentStorage、Preferences、键值型数据库与关系型数据库的选用边界](./workflows/data-persistence-preferences-kv-rdb.md) | PersistentStorage / Preferences / KV-Store / RDB 选型、落盘与线程进程边界，以及给编码 Agent 的上下文和验收 |
| [ArkUI 长列表渲染与组件复用：ForEach、LazyForEach、Repeat 与 @Reusable / @ReusableV2 的选用边界](./workflows/arkui-list-rendering-reuse.md) | ForEach / LazyForEach / Repeat 选型、@Reusable / @ReusableV2 边界，以及给编码 Agent 的上下文和验收 |
| [HarmonyOS 应用权限申请：system_grant 与 user_grant](./workflows/app-permissions-system-user-grant.md) | module.json5 声明、运行时检查与动态申请、用户拒绝后的二次引导，以及给编码 Agent 的上下文和验收 |
| [应用文件访问：应用沙箱目录、用户文件与 FilePicker / PhotoViewPicker 选用边界](./workflows/file-access-sandbox-user-files-pickers.md) | 沙箱 Context 路径、用户文件 Picker 选型、URI 与持久化授权边界，以及给编码 Agent 的上下文和验收 |
| [HarmonyOS 后台任务管理：短时、长时、延迟任务与代理提醒](./workflows/background-tasks-transient-continuous-deferred-reminder.md) | Transient / Continuous / WorkScheduler / Agent Reminder 选型、配额与生命周期红线，以及给编码 Agent 的上下文和验收 |
| [HarmonyOS 自动化测试与验收：Local Test、Instrument Test、Mock 与 UITest](./workflows/testing-hypium-local-instrument-uitest.md) | Local / Instrument / Mock / UITest 分层选型、CLI 与 Linux 限制、权限表述边界，以及给编码 Agent 的上下文和验收 |
| [服务卡片 Form Kit：ArkTS 卡片生命周期、刷新与点击跳转边界](./workflows/form-kit-arkts-widget.md) | 动态 / 静态 / 互动卡片、FormExtensionAbility 生命周期、主动与被动刷新、router / message / call 边界，以及给编码 Agent 的上下文和验收 |
| [ArkWeb：原生与前端双向通信、资源拦截与安全边界](./workflows/arkweb-jsbridge-intercept-security.md) | runJavaScript / JSBridge / WebMessagePorts、onInterceptRequest、setUrlTrustList 与安全红线，以及给编码 Agent 的上下文和验收 |

---

## 核心理念

### 1. 上下文工程优先

把项目结构、依赖、规范与约束喂给 AI，而不是让它猜。高质量上下文是可靠输出的前提。

### 2. 验证标准前置

先约定通过标准（编译、测试、静态检查、真机/模拟器验收等），再让 AI 生成或修改代码。

### 3. 迭代改进

AI 第一版输出通常需要人工校正；记录问题并改进提示词与工作流，下次更准确。

---

## 日更说明

本仓库采用**日更或高频更新**模式：

- 每次提交聚焦一个实战工作流、提示词或文档改进
- Issue 区欢迎提问和场景建议
- PR 欢迎补充你的鸿蒙 AI 协作经验

---

## 贡献方式

1. Fork 本仓库
2. 创建 feature 分支：`git checkout -b feature/your-workflow`
3. 提交：`git commit -m "新增：XXX 工作流"`
4. Push：`git push origin feature/your-workflow`
5. 提交 PR

所有贡献者将列入致谢。

---

## License

MIT License - 详见 [LICENSE](LICENSE)

Copyright (c) 2026 Loong (SSLoong)

---

## 联系方式

- 作者：Loong (SSLoong)
- GitHub：[@SSLoong](https://github.com/SSLoong)
- Issues：[Harmonyos-coding-kit/issues](https://github.com/SSLoong/Harmonyos-coding-kit/issues)

---

一起让鸿蒙开发更高效。
