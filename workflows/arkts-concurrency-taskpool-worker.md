# ArkTS 多线程并发：TaskPool、Worker 与 @Sendable 的选用边界

**让编码 Agent 先分清单线程异步与真正多线程，再选 TaskPool / Worker，并守住 @Concurrent 与 @Sendable 约束**

> 作者：Loong (SSLoong) | 日期：2026-12-19

编码 Agent 写鸿蒙并发代码时，最容易踩的坑不是「会不会开线程」，而是把 Web / Node 的 Worker 心智原样搬过来：在 `@Concurrent` 里捕获闭包变量；子线程间接 `import` 了含 `@Observed`、`AppStorage` 等 UI 装饰器的模块，运行时报 `xxx is not initialized`；把普通 JS `Array` / 对象字面量当成 `@Sendable` 引用传递；以及在非长时 TaskPool 任务里注册持久监听（如 `httpRequest.on`），任务返回后空闲线程被回收，后续回调异常甚至崩溃。

本工作流约定：先确认工程 API 版本，并分清「单线程异步 I/O」与「真正需要多线程的 CPU 密集 / 阻塞耗时」；再按官方边界在 TaskPool 与 Worker 之间选型；跨线程传数据时遵守结构化克隆、`@Concurrent` 与 `@Sendable` 规则；最后把可复制的上下文约束和验收清单交给编码 Agent。

下文的能力名称、时长上限、版本标记与约束均来自华为 HarmonyOS 官方文档核对。工程 API 版本未确认时，不要随意使用高版本接口。

---

## 目标

- 改动前确认工程 API 版本，并判断诉求是 Promise / async-await 的单线程异步，还是真正的多线程并发
- 按官方对比表在 TaskPool 与 Worker 之间选型，而不是默认照搬 Web Worker
- 跨线程传参时说清：结构化克隆拷贝、ArrayBuffer 转移、SharedArrayBuffer 共享、Sendable 引用传递各自适用什么
- `@Concurrent` 函数不捕获闭包；子线程依赖链不间接导入含 UI 装饰器 / 状态变量的模块
- 需要引用传递时用 `@Sendable` / `@arkts.collections` 等支持类型，而不是普通 JS `Array`、对象字面量
- 需要持续监听时用 `taskpool.LongTask` 或自行管理生命周期的 Worker，并在结束后释放
- 改动后让 Agent 回传选型结论、模块拆分说明与自检表，并在真机 / 模拟器上核对

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 图片处理、编解码、大数据聚合等 CPU 密集计算卡住 UI | 优先 TaskPool；任务相对独立、可调度 / 可取消 |
| 需要优先级、取消、延时、依赖、串行队列、任务组、周期或异步队列编排 | 用 TaskPool 内置能力，不要自己用多个 Worker 硬拼调度器 |
| 单次任务可能超过约 3 分钟的 CPU 密集计算，或要长期占住线程上下文 | 用 Worker，或 TaskPool 的长时任务 `LongTask`（按官方场景二选一） |
| 需要持续监听（网络 `on`、emitter 等），回调触发时间不确定 | 非长时 TaskPool 任务里注册持久监听有风险；改用 `LongTask` 或 Worker，并主动释放 |
| 子线程与宿主之间要传较大自定义对象，想降低序列化开销 | 改造为 Sendable 引用传递，并处理好并发读写 |
| Agent 生成的并发代码编译 / 运行报「闭包」「not initialized」「非 Sendable」 | 按本工作流核对 `@Concurrent`、模块拆分与 `@Sendable` 约束 |

不适合本工作流单独解决的情况：纯网络 / 文件 I/O 的 Promise 异步编排本身、业务算法正确性、以及 UI 布局与状态管理版本选型。那些决定之后，再回到这里处理是否需要多线程。

---

## 步骤

### Step 1: 先确认工程 API 版本与并发诉求

人工先确认这些事实，再让 Agent 改代码：

1. 工程实际使用的 API 版本。下文凡是写了「API version ×」的说明，都以这个版本为准。
2. 这次卡顿或耗时，本质是：
   - **单线程异步**：网络下载、文件读写等 I/O，用 Promise / async-await 即可，不必为了「异步」去开 TaskPool / Worker；
   - **真正多线程**：CPU 密集计算、会阻塞宿主线程的同步耗时，才需要 TaskPool 或 Worker。
3. 是否需要：任务取消、优先级、延时、依赖关系、串行 / 任务组 / 周期 / 异步队列等编排能力。
4. 是否需要长生命周期：持续监听、句柄常驻、超过普通 TaskPool 任务时长上限的计算。
5. 现有代码里是否已有 `taskpool`、`worker.ThreadWorker`、`@Concurrent`、`@Sendable` 用法，避免混用两套生命周期策略却不说明。

官方定位（摘要）：

- TaskPool 与 Worker 都为应用提供多线程环境，避免耗时任务阻塞宿主线程。
- **大多数相对独立的任务，优先推荐 TaskPool**（内置调度与线程池，开发者少管生命周期）。
- Worker 更适合需要长时间占据线程、强依赖线程上下文、或由开发者主动管理线程生命周期的场景。

**给 Agent 的提示**：

```markdown
先不要改代码。根据已打开的文件和我补充的工程 API 版本，列出：

1. 工程 API 版本
2. 这次诉求是单线程异步 I/O（Promise / async-await），还是真正需要多线程的 CPU 密集 / 阻塞耗时
3. 是否需要取消、优先级、延时、依赖、串行队列、任务组、周期任务、异步队列
4. 是否需要持续监听或长生命周期线程上下文
5. 现有代码是否已使用 taskpool / worker.ThreadWorker / @Concurrent / @Sendable

工程 API 版本：[填写]。不确定的地方标出来，不要猜，也不要把 Web/Node Worker 写法直接搬进来。
```

---

### Step 2: TaskPool 与 Worker 选型边界

两者均基于 **Actor 并发模型**：线程间隔离、**内存不共享**。通信靠序列化 / 消息或 Sendable 等官方支持的传递方式，不要按「共享堆里随便改同一个普通对象」来设计。

#### 对比表（依据官方「TaskPool和Worker的对比」）

| 维度 | TaskPool | Worker（`worker.ThreadWorker`） |
|------|----------|----------------------------------|
| 线程运行环境 | 基于 Worker 线程池，由系统调度器统一管理 | 独立运行环境（独立内存空间、EventLoop、CallStack 等） |
| 内存模型 | 线程间隔离，内存不共享 | 线程间隔离，内存不共享 |
| 参数传递机制 | 默认结构化克隆（Structured Clone）；另支持 ArrayBuffer 转移、SharedArrayBuffer 共享、Sendable 引用传递 | 同左 |
| 调度与生命周期 | 内置调度器；自动扩缩容与线程复用；无需手动管理任务负载下的线程生命周期 | 无内置调度器；须自行创建与销毁（`terminate`）；不支持自动复用 |
| 普通任务执行时长上限 | 约 3 分钟（**不含** Promise / async-await 异步调用如网络下载、文件读写的 I/O 耗时）；**长时任务** `taskpool.LongTask` **无执行时长上限** | 无执行时长上限 |
| 线程数量 | 线程池由系统自动管理，无需配置个数 | 同一进程下最多同时开启 **64** 个 Worker 线程（实际数量受进程内存限制） |
| 优先级 | 支持配置任务优先级 | 从 **API version 18** 开始支持配置 Worker 线程优先级 |
| 任务取消 | 支持（如 `taskpool.cancel`） | 不支持 |
| 延时执行 | 支持（如 `executeDelayed`） | 不支持 |
| 任务依赖 | 支持（如 `addDependency`） | 不支持 |
| 串行队列 | 支持（如 `SequenceRunner`） | 不支持 |
| 任务组 | 支持（如 `TaskGroup`） | 不支持 |
| 周期任务 | 支持（如 `executePeriodically`） | 不支持 |
| 异步队列 | 支持（如 `AsyncRunner`） | 不支持 |

#### 选型规则（可直接写进 Agent 上下文）

1. **相对独立、可结束的计算任务** → 优先 **TaskPool**。
2. **需要取消 / 优先级 / 延时 / 依赖 / 串行 / 任务组 / 周期 / 异步队列** → **TaskPool**（Worker 不具备这些内置编排）。
3. **需要长时间占据线程、强关联同步句柄、或开发者必须显式管生命周期** → **Worker**；若仍想留在 TaskPool 体系且无普通任务时长上限，用 **`taskpool.LongTask`**。
4. **API version 低于 18** 时，不要假设 Worker 已能配线程优先级；优先级诉求优先走 TaskPool。
5. **不要**为「网络请求本身」默认开多线程；I/O 异步耗时不计入 TaskPool 普通任务的 3 分钟上限，也通常不需要为了 await 去开 Worker。

#### 监听事件边界（易踩坑）

在**非长时** TaskPool 任务中注册持久监听（例如 `httpRequest.on('headersReceive', ...)`）存在风险：任务逻辑返回后，空闲线程可能被负载均衡回收；之后事件再来，可能出现功能异常、未定义行为甚至崩溃。

需要持续监听时：

- 使用 TaskPool **长时任务** `taskpool.LongTask`，并在拿到结果后调用官方提供的终止 / 释放接口（如 `terminateTask`）主动管理生命周期；或
- 使用 **Worker**，自行 `terminate` 销毁。

**给 Agent 的提示**：

```markdown
在 [模块 / 文件] 实现 [耗时任务]。工程 API 版本：[填写]。

选型结论先写清楚，再改代码：
- 若任务相对独立且需要调度/取消/优先级/队列编排 → TaskPool
- 若需要长占线程、持续监听或强依赖线程上下文 → Worker 或 taskpool.LongTask
- 不要在非长时 TaskPool 任务里注册 httpRequest.on 等持久监听
- 不要照搬 Web/Node 的 Worker 生命周期与共享内存假设
- API version 低于 18 时，不要使用「Worker 线程优先级」相关写法

改完后列出：选型理由、用到的 taskpool/worker API、任务是否 LongTask、如何取消或 terminate。
```

---

### Step 3: 跨线程数据传递、@Concurrent 与 @Sendable 约束

#### 参数传递机制

TaskPool 与 Worker **默认**均采用标准**结构化克隆（Structured Clone）**序列化拷贝传递。同时支持：

- **ArrayBuffer 转移**
- **SharedArrayBuffer 共享**
- **Sendable 对象引用传递**

普通 JS 对象 / `Array` / 对象字面量 / 数组字面量走的是拷贝，**不是** Sendable 引用传递。

#### @Concurrent 规范

1. **编译期禁止捕获闭包变量**。子线程所需数据必须通过函数**入参显式传入**。
2. **严格拆分纯数据 / 纯逻辑模块与 UI 模块**：
   - 子线程不支持 UI 装饰器与状态变量（如 `@Observed`、`@ObjectLink`、`AppStorage` 等）。
   - 即使子线程调用的类本身不含 UI，只要其所在文件或依赖链**间接导入**了含 UI 装饰器的类，模块解析就可能抛错中断，访问时出现 **`xxx is not initialized`**，功能失效甚至 crash。
3. 做法：把可在子线程使用的 class / 函数放到**不含 UI 装饰器**的独立 `.ets` 文件；UI 侧只负责组任务、收结果、再绑回状态与界面。

#### @Sendable 与共享容器规则

**支持类型**（摘要，以官方「Sendable对象简介」为准）：

- ArkTS 基本类型：`boolean` / `number` / `string` / `bigint` / `null` / `undefined`
- `const enum`
- `@arkts.collections` 共享容器：`collections.Array` / `Map` / `Set` 等
- `@arkts.utils` 工具：`locks.AsyncLock`、`ConditionVariable`、`SendableLruCache` 等
- 继承 `ISendable` 的 interface、`@Sendable class`、`@Sendable function`
- 官方接入 Sendable 的系统对象（共享用户首选项、可共享色彩管理、Sendable 图片处理、资源管理、Sendable 上下文等）
- 元素均为 Sendable 的联合类型

**关于 `@Sendable function` 与工程 API 版本**：

- 针对 **API version 12** 的工程，用 `@Sendable` 校验 Sendable function 时，需按官方说明在工程中配置 `"compatibleSdkVersionStage": "beta3"`，否则特性可能不生效。
- 针对 **API version 大于 12** 的工程，可直接使用 `@Sendable` 校验 Sendable function，无需再为该能力做上述额外配置。

**非 Sendable（常见误判）**：

- 普通 JS 内置对象（`Array`、`Map`、`Set` 等）
- 对象字面量、数组字面量  

它们跨线程是结构化克隆拷贝，不要写成「已经引用共享」。

**关键编译 / 运行约束**（摘要，以官方「Sendable使用规则与约束」为准）：

- Sendable 类只能继承 Sendable 类；非 Sendable 类不能继承 Sendable 类，也不能实现 `ISendable` 接口
- 成员变量必须是 Sendable 支持类型，且**必须赋初值**（不支持 `!` 非空断言）
- 不支持计算属性名（如 `['aaa']`、`[Enum.k]`）
- 不支持成员属性使用 `type` 类型别名
- Sendable 类内部不允许访问当前模块上下文变量；**从 API version 12 起**，支持使用 top-level 的 Sendable class 对象
- 初始化须用 Sendable 的 `new` 表达式，禁止用对象 / 数组字面量直接当成 Sendable 容器

**并发读写安全**：引用传递意味着多线程可能同时读写同一 Sendable 实例，需配合 `@arkts.utils` 中的 `locks.AsyncLock` 等做临界区保护，避免竞态。

#### 代码对照示例

正例：`@Concurrent` 只使用入参；Sendable + 共享容器；需要互斥时用异步锁。

```ts
import { taskpool, collections, ArkTSUtils } from '@kit.ArkTS';

@Sendable
class Payload {
  // 成员必须是 Sendable 类型且赋初值；不要用普通 Array / 对象字面量冒充引用共享
  values: collections.Array<number> = new collections.Array<number>();
  label: string = '';
}

@Concurrent
function sumPayload(data: Payload): number {
  // 正例：只用入参，不捕获外部闭包变量
  let total: number = 0;
  for (let i = 0; i < data.values.length; i++) {
    total += data.values[i];
  }
  return total;
}

async function runSum(): Promise<number> {
  const data: Payload = new Payload();
  data.values = new collections.Array<number>(1, 2, 3);
  data.label = 'demo';
  const task: taskpool.Task = new taskpool.Task(sumPayload, data);
  const result: number = await taskpool.execute(task) as number;
  return result;
}

@Sendable
class Counter {
  value: number = 0;
}

async function safeIncrease(counter: Counter, lock: ArkTSUtils.locks.AsyncLock): Promise<void> {
  await lock.lockAsync(async () => {
    // 多线程可能同时改同一 Sendable 实例时，用 AsyncLock 保护临界区
    counter.value += 1;
  });
}
```

常见反例（不要生成）：

```ts
// 反例 1：@Concurrent 捕获闭包
const factor: number = 2;

@Concurrent
function badCapture(n: number): number {
  return n * factor; // 禁止：捕获了外部闭包变量；应把 factor 作为入参传入
}

// 反例 2：把普通 Array / 字面量当 Sendable 引用传递
@Sendable
class BadHolder {
  // 编译/约束层面应使用 collections.Array，而不是普通 JS Array
  // nums: Array<number> = [1, 2, 3];
}

// 反例 3：子线程依赖链间接导入含 @Observed / AppStorage 的 UI 模块
// concurrent_logic.ets 里 import 了 page_vm.ets，而 page_vm.ets 含 @Observed
// → 模块解析可能中断，运行时出现 xxx is not initialized

// 反例 4：非长时任务里注册持久监听后直接返回
@Concurrent
function badListen(): void {
  // const httpRequest = http.createHttp();
  // httpRequest.on('headersReceive', ...); // 任务返回后线程可能被回收
}
```

持续监听应使用长时任务（示意，具体 API 以工程文档与 API 版本为准）：

```ts
import { taskpool } from '@kit.ArkTS';

@Concurrent
function listenInLongTask(): void {
  // 在 LongTask 中注册监听，并在业务结束后由宿主侧 terminateTask 释放
}

async function startLongListen(): Promise<void> {
  const task: taskpool.LongTask = new taskpool.LongTask(listenInLongTask);
  await taskpool.execute(task);
  // 拿到结果或不再需要监听时：按官方接口终止长时任务，释放线程
  // taskpool.terminateTask(task);
}
```

**给 Agent 的提示**：

```markdown
在 [文件] 实现跨线程任务。[简述数据与是否需要引用共享]。工程 API 版本：[填写]。

必须遵守：
- @Concurrent 禁止捕获闭包；所需数据全部通过入参传入
- 子线程用到的模块不得直接或间接导入含 @Observed、@ObjectLink、AppStorage 等 UI 装饰器/状态的文件
- 需要引用传递时使用 @Sendable / collections.* 等支持类型；普通 Array、对象字面量只是结构化克隆拷贝
- Sendable 成员必须赋初值，不用 !；不写计算属性名；成员类型不用 type 别名
- 多线程读写同一 Sendable 实例时使用 ArkTSUtils.locks.AsyncLock（或官方等价锁）
- 持续监听用 LongTask 或 Worker，并在结束后释放；不要在非长时 TaskPool 任务里挂持久 on 回调
- 不要编造未在官方文档出现的 API 或版本能力

改完后列出：传递方式（拷贝/转移/共享/Sendable）、涉及的文件拆分、以及自检表勾选结果。
```

---

### Step 4: 给编码 Agent 的提示词与验证清单

#### 可复制的上下文约束提示词模板

```markdown
你在鸿蒙（HarmonyOS / ArkTS）工程里实现并发任务。先读上下文，再改代码。

## 工程约束
- 工程 API 版本：[填写，例如 12 / 18 / …]
- 模块拆分：子线程逻辑放在不含 UI 装饰器的独立 .ets；禁止依赖链间接导入 @Observed / @ObjectLink / AppStorage 等 UI 模块
- 并发诉求：[CPU 密集计算 / 可取消批量任务 / 持续监听 / 长时训练 …]
- 选型结论：[TaskPool 普通任务 / taskpool.LongTask / worker.ThreadWorker]，理由：[一句话]

## 必须遵守的规则
1. 不要把 Web/Node Worker 或共享普通对象的写法搬进 ArkTS
2. 单线程 I/O 用 Promise/async-await；只有真正阻塞/CPU 密集才开多线程
3. TaskPool 与 Worker 均为 Actor 模型：线程隔离、内存不共享
4. @Concurrent：禁止闭包捕获；数据显式入参
5. 传参默认结构化克隆；ArrayBuffer 可转移；SharedArrayBuffer 可共享；只有 Sendable 才是引用传递
6. 普通 JS Array / Map / Set / 对象字面量 / 数组字面量 ≠ Sendable 引用共享；共享容器用 @arkts.collections
7. @Sendable class：只继承 Sendable；成员 Sendable 且赋初值；无计算属性名；成员不用 type 别名；注意模块上下文访问限制（API12+ top-level Sendable class）
8. @Sendable function：API version > 12 可直接校验；API version 12 需按官方配置 compatibleSdkVersionStage
9. 多线程读写同一 Sendable 用 ArkTSUtils.locks.AsyncLock 等保护
10. 非长时 TaskPool 任务禁止注册持久监听；持续监听用 LongTask 或 Worker，并 terminate/释放
11. Worker 优先级仅在 API version ≥ 18 时按官方能力使用；不要编造 API

## 回传自检表（必须逐条回答）
- [ ] API 版本与选型理由
- [ ] 是否避免了闭包捕获
- [ ] 子线程 import 依赖链是否已剥离 UI
- [ ] 传递方式是拷贝 / 转移 / SharedArrayBuffer / Sendable 中的哪一种
- [ ] 若用了 Sendable，成员初始化与容器类型是否合规
- [ ] 若有共享写，是否加了锁
- [ ] 若有监听，是否 LongTask/Worker 并说明如何释放
- [ ] 列出改动文件与用到的官方 API 名称（不要编造）
```

#### 验证步骤

1. **编译期检查**。闭包捕获、Sendable 继承 / 成员类型 / `!` 断言、错误装饰器组合，通常会在编译期暴露。以本工程工具链输出为准。
2. **模块依赖核对**。从 `@Concurrent` 入口静态看 import 图：是否间接碰到 `@Observed`、`AppStorage` 等 UI 模块；有则拆文件。
3. **真机 / 模拟器运行**。触发任务：UI 是否流畅；结果是否正确；取消路径（若有）是否生效。
4. **生命周期释放**。`LongTask` / Worker / 监听场景：结束后是否 `terminateTask` / `terminate`；重复进入退出是否泄漏线程或重复回调。
5. **竞态抽查**。对同一 Sendable 多任务并发写时，确认有锁或只读冻结策略，结果可复现、无随机错乱。

**给 Agent 的提示**：

```markdown
不要声称并发改造已经完成。请列出：

- 改了哪些文件
- TaskPool 还是 Worker（是否 LongTask），以及为什么
- @Concurrent 入参列表；确认无闭包捕获
- 子线程依赖的模块列表；确认无 UI 装饰器间接导入
- 数据传递方式；若 Sendable，列出类型与是否加锁
- 监听与释放方式（如有）
- 编译是否通过；若未实际编译，明确说明
- 我应在真机/模拟器上做哪些操作，预期看到什么

不要编造未在官方文档出现的 API、版本号或命令。
```

---

## 验收

- [ ] 已确认工程 API 版本；带版本标记的能力（如 Worker 优先级自 API version 18、`@Sendable function` 在 API12 与 >12 的配置差异等）均按该版本理解
- [ ] 已区分单线程异步 I/O 与真正多线程诉求，没有为纯 await 网络/文件去生造 Worker
- [ ] 选型符合官方边界：相对独立可调度任务优先 TaskPool；长占线程 / 强上下文 / 需显式管理生命周期用 Worker 或 `LongTask`
- [ ] 需要取消、优先级、延时、依赖、串行队列、任务组、周期任务、异步队列时使用了 TaskPool 对应能力，而不是用 Worker 硬拼
- [ ] `@Concurrent` 未捕获闭包；子线程所需数据均由入参传入
- [ ] 子线程模块拆分正确：依赖链未间接导入含 `@Observed` / `@ObjectLink` / `AppStorage` 等 UI 能力的文件；无 `xxx is not initialized` 类问题
- [ ] 跨线程传递方式声明正确：默认结构化克隆；未把普通 `Array` / 对象字面量当成 Sendable 引用共享
- [ ] 使用 `@Sendable` 时满足继承、成员类型、赋初值、无计算属性名、无成员 `type` 别名等约束；共享写有锁或其他官方安全手段
- [ ] 持续监听未放在非长时 TaskPool 任务中；`LongTask` / Worker 场景有明确释放路径
- [ ] 编译通过
- [ ] 真机或模拟器上验证过执行结果、必要时的取消 / 释放，以及并发写场景（如有）
- [ ] 代码里没有本次未核对的 API、版本号或命令

---

## 相关资源

选型与规范：

- [TaskPool和Worker的对比](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/taskpool-vs-worker)：实现特点、适用场景与选型依据
- [TaskPool使用规范](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/task-pool-usage-guidelines)：模块拆分、`@Concurrent`、长时任务与监听边界等

Sendable：

- [Sendable对象简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-sendable)：Sendable 协议、支持类型与 `@Sendable` 装饰器
- [Sendable使用规则与约束](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/sendable-constraints)：继承、成员、上下文访问与初始化等约束
