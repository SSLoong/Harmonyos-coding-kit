# HarmonyOS 后台任务管理：短时任务、长时任务、延迟任务与代理提醒的选用边界与生命周期

**让编码 Agent 先认清后台挂起与资源配额，再在 Transient / Continuous / WorkScheduler / Agent Reminder 四类受约束任务中选型，并守住申请时机、权限配置与取消释放红线**

> 作者：Loong (SSLoong) | 日期：2026-12-24

编码 Agent 接鸿蒙「后台还能跑一会儿」需求时，最容易踩的坑不是「会不会调一个 API」，而是把 Android 前台服务 / iOS Background Modes 心智原样搬过来：应用退后台后仍指望普通定时器、公共事件或 TaskPool/Worker 保活；前台没申请、退到后台很久才去 `requestSuspendDelay`；长时任务挂了 `audioPlayback` 却不真正播音频；把 WorkScheduler 当成精确定时器；代理提醒未声明 `PUBLISH_AGENT_REMINDER` 或未走通知授权；以及任务结束后不 `cancel` / `stop`，浪费当日配额或触发系统挂起与终止。

本工作流约定：先确认工程 API 版本，并理解「退后台一段时间后进程会被挂起、超配额会被终止」这一管控背景；再按业务实时性、用户可感知性、条件调度与进程可终止后提醒四类诉求，在短时任务、长时任务、延迟任务与代理提醒之间选型；配置权限 / `backgroundModes` / ExtensionAbility 时对照官方边界；任务完成或即将超时必须主动取消；最后把可复制的上下文约束和验收清单交给编码 Agent。

下文的 Kit 名称、配额、版本差异与接口行为均来自华为 HarmonyOS 官方 Background Tasks Kit 文档核对。工程 API 版本未确认时，不要随意使用带版本标记的接口（如 API 21 多长时任务、`taskKeeping` 的 ACL 要求），也不要编造官方没写的参数、错误码语义或设备开放范围。不要把多线程（TaskPool / Worker）误当成后台保活手段——并发选型见 [ArkTS 多线程并发工作流](./arkts-concurrency-taskpool-worker.md)。

---

## 目标

- 改动前确认工程 API 版本，并判断诉求属于：短时收尾、用户可感知的长时后台、条件可延迟调度、还是进程终止后的定时提醒
- 说清后台管控背景：挂起后定时器 / 公共事件与 CPU / 网络 / GPS / 蓝牙等不可用；内存、CPU 占比与 24 小时磁盘写 IO 有配额；超配额可被终止；须使用规范内四类后台任务
- 按官方边界在 Transient / Continuous / WorkScheduler / Agent Reminder 之间选型，而不是默认「开个线程」或「设个定时器」
- 短时任务：在前台或 `onBackground` 内申请；遵守并发数与日配额；超时前回调中 `cancelSuspendDelay`，完成后主动取消
- 长时任务：声明 `KEEP_BACKGROUND_RUNNING` 与匹配的 `backgroundModes`；业务与模式一致；按 API 版本使用单任务或多任务接口；用户删通知即停
- 延迟任务：实现 `WorkSchedulerExtensionAbility`；单次回调 ≤ 2 分钟；接受活跃分组频控，不当精确定时器
- 代理提醒：声明 `PUBLISH_AGENT_REMINDER` 并请求通知授权；认清设备管控与开放类目限制，或改用 Calendar Kit
- 改动后让 Agent 回传选型结论、配置片段、生命周期取消路径与自检表，并在真机 / 模拟器上走通申请 / 超时 / 取消 / 通知删除等路径

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 退后台前需短暂保存状态、发完最后一条消息等实时收尾 | 短时任务（Transient Task）；无需额外权限，但须守申请时机与配额 |
| 音视频播放、导航、录制、数据传输、蓝牙、多设备互联、音视频通话、可感知计算等长时间后台 | 长时任务（Continuous Task）；声明权限与 `backgroundModes`，通知栏可感知 |
| 日志上报、缓存清理、条件满足后再同步等时效性不高的工作 | 延迟任务（WorkScheduler）；由系统按网络 / 充电 / 存储 / 电池等条件调度 |
| 倒计时、日历事件、闹钟类提醒，即使应用退后台或进程终止也要触发 | 代理提醒（Agent-Powered Reminder）；系统代理发布，受设备与类目管控 |
| Agent 用 TaskPool / Worker / `setTimeout` 试图「后台保活」 | 先纠正选型：多线程不解后台挂起；回到本工作流四类任务 |
| 长时任务申请了 `audioPlayback` / `dataTransfer` 等却被系统取消 | 按一致性校验与实况窗进度更新规则自检，见 Step 3 |
| 代理提醒在手机 / 平板上无法使用 | 核对是否需申请开放能力，或改用 Calendar Kit，见 Step 5 |

不适合本工作流单独兜住的情况：具体业务算法正确性、推送（Push）通道、厂商特殊保活白名单、以及 Calendar Kit 的完整接入细节。那些决定之后，再回到这里处理是否、以及如何申请规范内后台任务。

---

## 步骤

### Step 1: 先确认工程 API 版本与后台诉求

人工先确认这些事实，再让 Agent 改配置或代码：

1. 工程实际使用的 API 版本。下文凡是写了「API version ×」的说明（长时任务数量、`taskKeeping` 设备与 ACL、ContinuousTaskRequest 等），都以这个版本为准。
2. 应用退后台后，这次诉求本质是：
   - **短时收尾**：实时性高、耗时不长（状态保存、消息发送等）→ Transient；
   - **用户可感知的长时间运行**（播放、导航、传输等）→ Continuous；
   - **可延迟、可条件触发**（日志、清理、条件同步）→ WorkScheduler；
   - **进程可能已死仍要提醒**（倒计时 / 日历 / 闹钟）→ Agent Reminder。
3. 目标设备形态：手机、平板、PC/2in1、智慧屏、智能穿戴等（代理提醒与 `taskKeeping` 的设备边界不同）。
4. 是否已声明相关权限与 `backgroundModes`，是否已有 `WorkSchedulerExtensionAbility` 或提醒槽位配置。
5. 是否误把 TaskPool / Worker / 普通定时器当成后台方案——若是，先交叉对照 [并发工作流](./arkts-concurrency-taskpool-worker.md)，再回到本选型。

官方管控背景（摘要，见「后台任务概述」）：

- 应用退至后台一段时间后，进程会被**挂起**：无法使用定时器、公共事件等软件资源，也无法使用 CPU、网络、GPS、蓝牙等硬件资源。
- 资源不足时，系统会**终止**进程。
- 系统对内存、CPU 占比及 **24 小时磁盘写 IO** 有配额上限；后台超配额会被终止。
- 须使用规范内受约束的四类后台任务；**多线程不是后台保活手段**。

官方 Kit：`@kit.BackgroundTasksKit`（含 `backgroundTaskManager`、`workScheduler`、`WorkSchedulerExtensionAbility`、`reminderAgentManager`）。

#### 四类任务选型对照（摘要）

| 类型 | 核心诉求 | 进程/生命周期要点 | 权限与配置 |
|------|----------|-------------------|------------|
| 短时任务 Transient | 实时、短耗时收尾 | 申请后延迟挂起；有日配额与单次上限；须主动取消 | 无需配置权限；须在前台或 `onBackground` 内申请 |
| 长时任务 Continuous | 用户可感知的长时间后台 | 通知栏关联；删通知即停；业务与 `backgroundModes` 须一致 | `ohos.permission.KEEP_BACKGROUND_RUNNING` + `abilities[].backgroundModes` |
| 延迟任务 WorkScheduler | 条件可延迟调度 | 系统单独创建 Extension 进程；活跃分组频控 | 注册 `WorkSchedulerExtensionAbility` |
| 代理提醒 Reminder | 退后台/进程终止后仍提醒 | 系统代理触发；受设备与类目管控 | `ohos.permission.PUBLISH_AGENT_REMINDER` + 通知授权 |

**给 Agent 的提示**：

```markdown
先不要改代码。根据已打开的文件和我补充的工程 API 版本，列出：

1. 工程 API 版本
2. 退后台后的真实诉求：短时收尾 / 用户可感知长时 / 条件延迟调度 / 进程终止后提醒
3. 目标设备形态（手机、平板、PC/2in1、智慧屏、穿戴等）
4. 是否已有 KEEP_BACKGROUND_RUNNING、backgroundModes、WorkSchedulerExtensionAbility、PUBLISH_AGENT_REMINDER 等配置
5. 现有代码是否误用 TaskPool/Worker/定时器当作后台保活

工程 API 版本：[填写]。不确定的地方标出来，不要猜，也不要把 Android/iOS 后台保活写法直接搬进来。
```

---

### Step 2: 短时任务（Transient Task）

适用：实时性高、耗时不长的后台收尾（状态保存、消息发送等）。

#### 边界与配额（依据「短时任务」）

- **权限**：无需配置权限。
- **申请时机**：须在**前台**或 **`onBackground` 回调内**申请，否则失败。不要等进程已被挂起后再申请。
- **数量**：同一时刻最多 **3** 个短时任务。
- **配额**：
  - 单日（24 小时内）默认配额 **10 分钟**；
  - 单次最大 **3 分钟**；
  - 低电量（`BatteryCapacityLevel.LEVEL_LOW`）时，单次默认 **1 分钟**；
  - **仅应用在后台时计时**；多个短时任务并发时**不重复计时**。
- **超时回调**：即将超时前（一般约 **6 秒**）系统触发回调；须在回调中调用 `cancelSuspendDelay`。
- **完成后**：任务结束后也须主动 `cancelSuspendDelay`，避免浪费当日配额或触发系统挂起 / 终止。

#### 核心接口

- `backgroundTaskManager.requestSuspendDelay(reason, callback)`：申请短时任务，拿到 `requestId`。
- `backgroundTaskManager.getRemainingDelayTime(requestId)`：查询剩余时间。
- `backgroundTaskManager.cancelSuspendDelay(requestId)`：取消短时任务（超时回调中与任务完成时均须调用）。

#### 示意（接口名以官方为准；勿编造未核对参数）

```ts
import { backgroundTaskManager } from '@kit.BackgroundTasksKit';

// 示意：须在前台或 Ability 的 onBackground 内调用
function requestTransientWork(): void {
  const delayInfo = backgroundTaskManager.requestSuspendDelay('save state before suspend', () => {
    // 即将超时（约 6 秒前）回调：必须取消，避免被系统强制挂起/终止
    backgroundTaskManager.cancelSuspendDelay(delayInfo.requestId);
  });
  const requestId = delayInfo.requestId;

  // 业务收尾完成后同样必须主动取消
  // ... do short work ...
  backgroundTaskManager.cancelSuspendDelay(requestId);
}
```

**给 Agent 的提示**：

```markdown
在 [Ability/文件] 为 [短时收尾场景] 接入短时任务。工程 API 版本：[填写]。

必须遵守：
- 仅在前台或 onBackground 回调内 requestSuspendDelay；不要在已挂起后再申请
- 同一时刻短时任务不超过 3 个；注意单日 10 分钟与单次 3 分钟（低电量 1 分钟）配额
- 超时回调与业务完成路径都必须 cancelSuspendDelay
- 不要用短时任务承载长时间播放/导航；那些走长时任务
- 不要把 TaskPool/Worker 当成短时任务的替代保活手段
- 不要编造未核对的 API、错误码或配额数字

改完后列出：申请调用点、requestId 生命周期、取消路径（超时 + 完成）。
```

---

### Step 3: 长时任务（Continuous Task）

适用：需要长时间运行在后台、且用户可感知的场景（音视频播放、导航、录制、数据传输、蓝牙相关、多设备互联、音视频通话、计算任务等）。

#### 权限与配置

1. 在 `module.json5` 声明 `ohos.permission.KEEP_BACKGROUND_RUNNING`（声明与 `user_grant` / `system_grant` 差异见 [权限工作流](./app-permissions-system-user-grant.md)）。
2. 在对应 UIAbility 的 `abilities[].backgroundModes` 中声明与业务匹配的配置项，例如：
   - `dataTransfer`
   - `audioPlayback`
   - `audioRecording`
   - `location`
   - `bluetoothInteraction`
   - `multiDeviceConnection`
   - `voip`
   - `taskKeeping`
3. **`taskKeeping` 版本与设备边界**：
   - API version **20 及之前**：仅对 **PC/2in1** 开放；
   - API version **21** 起：非 PC/2in1 须申请 ACL 权限 `ohos.permission.KEEP_BACKGROUND_RUNNING_SYSTEM`。

#### 通知栏、一致性与 dataTransfer

- 申请成功后，通知栏显示关联消息；**用户删除通知会自动停止长时任务**。
- 系统会做**业务一致性校验**：不能「挂羊头卖狗肉」（例如申请 `audioPlayback` 却未实际播放）。
- `dataTransfer`：须通过**实况窗**更新进度；**首次更新后超过 10 分钟未再更新**会被系统取消。

#### 核心接口与版本差异

- 申请 / 停止：`startBackgroundRunning` / `stopBackgroundRunning`。
- **API version 20 及之前**：一个 UIAbility **同一时刻仅支持申请 1 个**长时任务。
- **API version 21 起**：通过 `startBackgroundRunning(context, request: ContinuousTaskRequest)`，单个 UIAbility 同一时刻最多申请 **10** 个；对应停止接口为 `stopBackgroundRunning(context, continuousTaskId)`。

#### 配置示意（字段名以官方为准）

```json5
{
  "module": {
    "requestPermissions": [
      {
        "name": "ohos.permission.KEEP_BACKGROUND_RUNNING"
      }
    ],
    "abilities": [
      {
        "name": "EntryAbility",
        "backgroundModes": [
          "audioPlayback"
          // 按真实业务选择；勿声明未使用的 mode
        ]
      }
    ]
  }
}
```

```ts
import { backgroundTaskManager } from '@kit.BackgroundTasksKit';

// 示意：API ≤ 20 常见单任务路径；API 21+ 多任务请使用 ContinuousTaskRequest 与 continuousTaskId
// backgroundTaskManager.startBackgroundRunning(context, bgMode, wantAgent)
// backgroundTaskManager.stopBackgroundRunning(context)
```

**给 Agent 的提示**：

```markdown
在 [UIAbility] 为 [播放/导航/传输/…] 接入长时任务。工程 API 版本：[填写]。

必须遵守：
- module.json5 声明 ohos.permission.KEEP_BACKGROUND_RUNNING
- backgroundModes 与真实业务一致；禁止申请未使用的 mode
- taskKeeping：按 API 版本与设备（PC/2in1 vs 其他 + ACL）核对，不要默认所有设备可用
- API ≤ 20：同一 UIAbility 同时仅 1 个长时任务；API ≥ 21：可用 ContinuousTaskRequest，最多 10 个，停止时带 continuousTaskId
- dataTransfer 须实况窗更新进度，避免超过 10 分钟无更新被取消
- 业务结束必须 stopBackgroundRunning；告知产品：用户删通知会停任务
- 权限声明细节交叉参考 app-permissions-system-user-grant 工作流
- 不要编造未核对的 backgroundModes 取值或版本能力

改完后列出：权限与 backgroundModes 片段、start/stop 调用点、API 版本对应的单/多任务路径。
```

---

### Step 4: 延迟任务（Deferred Task / WorkScheduler）

适用：时效性要求不高、可由系统按网络 / 充电 / 存储 / 电池等条件统一调度的任务（日志上报、缓存清理、条件同步等）。

#### 组件与配置

- 继承 `WorkSchedulerExtensionAbility`，实现 `onWorkStart` / `onWorkStop`。
- 在 `module.json5` 注册对应 ExtensionAbility。
- 系统会**单独创建 Extension 进程**承载，不要假设与主 UI 进程共享未持久化的内存状态。

#### 数量、超时与频控

- 同一时刻最多 **10** 个延迟任务。
- 单次回调最长运行 **2 分钟**；超时不取消会**终止 Extension 进程**。
- 系统按应用**活跃分组**限制执行频率（摘要）：
  - 活跃：约 **2h**
  - 经常使用：约 **4h**
  - 常用：约 **24h**
  - 极少使用：约 **48h**
  - 受限使用与从未使用：**禁止**
- 因此**不能当作精确定时器**使用。

#### 核心接口

- `workScheduler.startWork`
- `workScheduler.stopWork`
- `workScheduler.stopAndClearWorks`
- `workScheduler.getWorkStatus`
- `workScheduler.obtainAllWorks`
- `workScheduler.isLastWorkTimeOut`

#### 调试验证

可通过 `hidumper -s 1904 -a '-t <bundleName> <ExtensionAbilityName>'` 验证回调是否触发（以官方调试说明为准）。

**给 Agent 的提示**：

```markdown
为 [日志上报/缓存清理/条件同步] 接入 WorkScheduler 延迟任务。工程 API 版本：[填写]。

必须遵守：
- 实现 WorkSchedulerExtensionAbility 的 onWorkStart / onWorkStop，并在 module.json5 注册
- 单次回调内工作控制在 2 分钟内；超时风险要主动收尾，避免 Extension 被终止
- 同一时刻不超过 10 个；用 startWork/stopWork/stopAndClearWorks 管理生命周期
- 不要按「每 N 分钟必跑」设计；接受活跃分组频控
- 需要精确闹钟/倒计时请改代理提醒或日历方案，而不是 WorkScheduler
- 调试可用 hidumper -s 1904 …（bundleName 与 Extension 名按工程填写）
- 不要编造未核对的调度条件字段或错误码

改完后列出：Extension 类名与 module 注册、WorkInfo 条件、启停接口调用点。
```

---

### Step 5: 代理提醒（Agent-Powered Reminder）

适用：应用退后台或进程终止后，仍需由系统代理触发的定时提醒。

#### 提醒类型

- 倒计时：`REMINDER_TYPE_TIMER`
- 日历：`REMINDER_TYPE_CALENDAR`
- 闹钟：`REMINDER_TYPE_ALARM`

#### 权限与通知

- 声明 `ohos.permission.PUBLISH_AGENT_REMINDER`。
- **请求通知授权**（用户未授权通知时，提醒无法按预期展示）。

#### 设备与管控限制

- 适用于：手机、平板、PC/2in1、智慧屏、智能穿戴。
- **手机 / 平板 / PC/2in1 存在管控**；智慧屏、智能穿戴无该管控说明。
- 受管控设备须通过华为侧申请**代理提醒开放能力**，且仅限工具、商务、效率、金融理财、教育、生活服务、旅游、医疗、运动健康、游戏类应用；**禁止营销类**（如电商抢购、直播预约）。
- 不符合开放条件时，可改用 **Calendar Kit** 等官方替代方案，而不是强行绕过管控。

#### 核心接口

- `reminderAgentManager.publishReminder`
- `reminderAgentManager.cancelReminder`
- `reminderAgentManager.getValidReminders`
- `reminderAgentManager.cancelAllReminders`
- `reminderAgentManager.addNotificationSlot`
- `reminderAgentManager.removeNotificationSlot`

**给 Agent 的提示**：

```markdown
为 [倒计时/日历/闹钟] 接入代理提醒。工程 API 版本：[填写]；目标设备：[填写]。

必须遵守：
- 声明 ohos.permission.PUBLISH_AGENT_REMINDER，并完成通知授权
- 提醒类型使用 REMINDER_TYPE_TIMER / CALENDAR / ALARM 之一，与产品语义一致
- 手机/平板/PC/2in1：先确认是否已获代理提醒开放能力；类目须符合官方白名单，禁止营销抢购/直播预约类
- 无开放能力或不符类目：改用 Calendar Kit 等官方路径，不要伪造可上架的绕过方案
- 提供 cancelReminder / cancelAllReminders 与槽位 add/remove 的清理路径
- 不要编造未核对的提醒字段、配额或设备白名单

改完后列出：权限与通知授权路径、publish 参数要点、取消与槽位管理、开放能力/替代方案结论。
```

---

### Step 6: 常见误用（只列官方有依据的）

1. **用 TaskPool / Worker / 普通定时器「保活」** → 挂起后软件定时与硬件资源不可用；多线程不解后台管控。
2. **短时任务申请时机错误** → 须在前台或 `onBackground` 内申请，否则失败。
3. **短时任务不取消** → 浪费单日配额，或超时后被系统挂起 / 终止；超时回调与完成后均须 `cancelSuspendDelay`。
4. **短时任务扛长业务** → 单次最长约 3 分钟（低电量约 1 分钟），长时播放 / 导航应走 Continuous。
5. **长时任务 mode 与业务不一致** → 系统一致性校验可取消任务（如 `audioPlayback` 未播放）。
6. **`dataTransfer` 长时间不更新实况窗进度** → 首次更新后超过 10 分钟未更新会被取消。
7. **忽略通知与长时任务绑定** → 用户删除通知会自动停止长时任务。
8. **API ≤ 20 却按多长时任务设计** → 同一 UIAbility 同时仅 1 个；API 21+ 才支持最多 10 个。
9. **`taskKeeping` 设备 / ACL 未核对** → API 20 及之前仅 PC/2in1；API 21+ 非 PC/2in1 需 `KEEP_BACKGROUND_RUNNING_SYSTEM`。
10. **WorkScheduler 当精确定时器** → 受活跃分组频控（2h / 4h / 24h / 48h / 禁止），不能保证定点执行。
11. **Extension 回调超过 2 分钟不收尾** → 系统可终止 Extension 进程。
12. **代理提醒未声明权限或未通知授权** → 无法按预期发布。
13. **受管控设备未申请开放能力或用于营销抢购** → 官方禁止；应申请能力或改用 Calendar Kit。

---

### Step 7: 给编码 Agent 的提示词与验证清单

#### 可复制的上下文约束提示词模板

```markdown
你在鸿蒙（HarmonyOS / ArkTS）工程里实现或修改后台任务。先读上下文，再改 module.json5 与业务代码。

## 工程约束
- 工程 API 版本：[填写]
- 后台诉求：[短时收尾 / 长时可感知 / 条件延迟 / 进程终止后提醒]
- 选型结论：[Transient / Continuous / WorkScheduler / Agent Reminder]，理由：[一句话]
- 目标设备：[手机 / 平板 / PC/2in1 / 智慧屏 / 穿戴 / …]
- 相关权限与配置现状：[KEEP_BACKGROUND_RUNNING / backgroundModes / Extension / PUBLISH_AGENT_REMINDER / 通知授权 / 开放能力]

## 必须遵守的规则
1. 以官方 Background Tasks Kit 为准；不要套 Android 前台服务或 iOS 随意 Background Modes 心智
2. 退后台会挂起；超内存/CPU/24h 写 IO 配额可被终止；禁止用 TaskPool/Worker/定时器伪保活
3. Transient：前台或 onBackground 内 requestSuspendDelay；同时 ≤3；配额与单次上限按官方；超时与完成都 cancelSuspendDelay
4. Continuous：声明 KEEP_BACKGROUND_RUNNING + 匹配 backgroundModes；业务一致；dataTransfer 实况窗进度；按 API 版本处理 1 个 vs 最多 10 个；结束 stop；用户删通知即停
5. taskKeeping 按 API 版本与设备/ACL 核对；不要默认全设备可用
6. WorkScheduler：Extension + onWorkStart/onWorkStop；同时 ≤10；单次 ≤2 分钟；接受活跃分组频控，不当精确定时器
7. Reminder：PUBLISH_AGENT_REMINDER + 通知授权；TIMER/CALENDAR/ALARM；受管控设备需开放能力且类目合规，否则 Calendar Kit
8. 不要编造未核对的 API、错误码、版本号、配额或设备开放范围

## 权限与协作边界（表述要准确）
- Agent 可以自主：选型说明、补 module.json5、实现申请/取消/启停、编写 Extension 与提醒发布/取消、整理自检表
- 申请代理提醒开放能力、ACL（如 KEEP_BACKGROUND_RUNNING_SYSTEM）、上架类目认定等关键流程，须人工确认；这不等于 Agent 不能先改工程内配置与代码

## 回传自检表（必须逐条回答）
- [ ] API 版本与选型理由（为何不是另外三类）
- [ ] 是否排除了 TaskPool/Worker/定时器伪保活
- [ ] Transient：申请时机、requestId、超时与完成取消路径、配额考量
- [ ] Continuous：权限、backgroundModes、一致性、实况窗（若 dataTransfer）、start/stop 与 API 单/多任务路径
- [ ] WorkScheduler：Extension 注册、2 分钟内收尾、频控预期、hidumper 验证方式
- [ ] Reminder：权限、通知授权、类型、设备管控/开放能力或 Calendar 替代结论
- [ ] 列出改动文件与用到的官方 API 名称
- [ ] 哪些已自主完成，哪些开放能力/ACL/上架认定待人工确认
- [ ] 建议的真机验证：退后台、超时取消、删通知停任务、Extension 回调、提醒触发
```

#### 验证步骤

1. **静态配置**。`module.json5` 中权限、`backgroundModes`、ExtensionAbility 注册语法正确；提醒权限已声明。
2. **编译与安装**。以本工程工具链为准；未声明权限或 mode 不匹配通常在运行期失败或被系统取消。
3. **短时路径**。前台或 `onBackground` 内申请成功；`getRemainingDelayTime` 可读；完成后取消；必要时验证超时回调内取消。
4. **长时路径**。启动后通知栏可见；业务与 mode 一致；结束后 `stopBackgroundRunning`；删除通知后任务停止；`dataTransfer` 场景确认实况窗进度更新。
5. **延迟路径**。满足条件后 `onWorkStart` 触发；2 分钟内结束；可用 `hidumper -s 1904 -a '-t <bundleName> <ExtensionAbilityName>'` 辅助验证。
6. **提醒路径**。通知授权后 `publishReminder`；到点触发；`cancelReminder` / `cancelAllReminders` 生效；受管控设备确认开放能力或替代方案。
7. **负面用例**。挂起后普通定时器不工作；错误时机申请短时失败；错误 mode 被一致性校验取消——与预期一致即可，不要靠「再开线程」绕过。

**给 Agent 的提示**：

```markdown
不要声称后台任务已完成。请列出：

- 改了哪些文件（module.json5、Ability/Extension、业务 ts/ets）
- 选型与 API 版本相关分支（尤其长时任务 1 vs 10、taskKeeping）
- 申请/取消/启停调用点与通知/实况窗行为
- 编译是否通过；若未实际编译，明确说明
- 我应在真机/模拟器上做的退后台、删通知、超时、Extension、提醒测试步骤与预期
- 是否涉及代理提醒开放能力或 ACL 待人工审批

不要编造未在官方文档出现的 API、配额、版本能力或命令。
```

---

## 验收

- [ ] 已确认工程 API 版本；带版本标记的能力（长时任务数量、`ContinuousTaskRequest`、`taskKeeping` 设备与 ACL 等）均按该版本理解
- [ ] 已区分短时 / 长时 / 延迟 / 代理提醒四类诉求，没有用 TaskPool、Worker 或普通定时器充当后台保活
- [ ] 短时任务：在前台或 `onBackground` 内申请；同时不超过 3 个；理解日配额与单次上限；超时回调与完成后均 `cancelSuspendDelay`
- [ ] 长时任务：已声明 `ohos.permission.KEEP_BACKGROUND_RUNNING` 与匹配的 `backgroundModes`；业务与 mode 一致；`dataTransfer` 有实况窗进度更新策略；按 API 版本正确 start/stop；知晓用户删通知会停任务
- [ ] `taskKeeping` 仅在设备与 API / ACL 条件满足时使用，未默认全端可用
- [ ] 延迟任务：已注册 `WorkSchedulerExtensionAbility`；单次回调控制在 2 分钟内；接受活跃分组频控，未当精确定时器
- [ ] 代理提醒：已声明 `PUBLISH_AGENT_REMINDER` 并处理通知授权；类型为 TIMER / CALENDAR / ALARM 之一；受管控设备已确认开放能力或改用 Calendar Kit；无营销抢购类滥用
- [ ] 与 [权限工作流](./app-permissions-system-user-grant.md)、[并发工作流](./arkts-concurrency-taskpool-worker.md) 的交叉说明无冲突
- [ ] 编译通过（或明确说明未编译及原因）
- [ ] 真机或模拟器验证过申请成功、取消/停止、删通知（长时）、Extension 回调或 hidumper（延迟）、提醒触发（如有）中与本次改动相关的路径
- [ ] 回传区分 Agent 已自主完成项与待人工确认的开放能力 / ACL / 上架项
- [ ] 文档与代码中没有本次未核对的 API、版本号、配额、错误码或命令

---

## 相关资源

后台任务指南：

- [后台任务概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/background-task-overview)：挂起与终止、资源配额、四类任务定位
- [短时任务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/transient-task)：申请时机、配额、`requestSuspendDelay` / `cancelSuspendDelay`
- [长时任务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/continuous-task)：权限与 `backgroundModes`、一致性校验、API 版本与多任务
- [延迟任务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/work-scheduler)：`WorkSchedulerExtensionAbility`、频控与调试
- [代理提醒](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agent-powered-reminder)：提醒类型、权限、设备管控与开放能力

交叉：

- [HarmonyOS 应用权限申请：system_grant 与 user_grant](./app-permissions-system-user-grant.md)：`KEEP_BACKGROUND_RUNNING` / `PUBLISH_AGENT_REMINDER` 等声明与动态申请边界
- [ArkTS 多线程并发：TaskPool、Worker 与 @Sendable](./arkts-concurrency-taskpool-worker.md)：多线程用于计算并发，**不是**后台保活手段
