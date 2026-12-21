# 应用数据持久化：PersistentStorage、Preferences、键值型数据库与关系型数据库的选用边界

**让编码 Agent 先分清 UI 状态、配置项与业务数据，再选 PersistentStorage / Preferences / KV-Store / RDB，并守住落盘、线程与多进程边界**

> 作者：Loong (SSLoong) | 日期：2026-12-21

编码 Agent 写鸿蒙持久化时，最容易踩的坑不是「会不会调 put / insert」，而是把四套机制当成同一类「本地存储」：用 `PersistentStorage` 扛业务列表；把 `Preferences` 当数据库堆大量结构化数据；XML 模式下 `put` 完不调 `flush`，杀进程后配置丢失；在 UI 线程同步创建大数据量 Preferences 或做关系型大数据查询，出现卡顿甚至 `appfreeze`；默认 XML 首选项在多进程里读写，文件损坏；以及在键值库事件回调里改 UI。还有一类更隐蔽：状态管理 V2 工程里继续用 `PersistentStorage`，或把 `PersistenceV2` 与 `Preferences` 混用同一份业务数据。

本工作流约定：先确认工程 API 版本，并判断这次要落盘的是 UI 状态、应用配置，还是业务数据；再按官方对比在 PersistentStorage、Preferences、键值型数据库（KV-Store）与关系型数据库（RDB）之间选型；落盘时机、线程与进程边界按各机制自己的文档执行；最后把可复制的上下文约束和验收清单交给编码 Agent。

下文的定位、容量上限、版本标记与约束均来自华为 HarmonyOS 官方文档核对。工程 API 版本未确认时，不要随意使用带版本标记的接口，也不要编造官方没写的查询能力或落盘语义。

---

## 目标

- 改动前确认工程 API 版本，并判断诉求是恢复 UI 状态、保存应用配置，还是持久化业务数据
- 按官方对比在 PersistentStorage、Preferences、KV-Store、RDB 之间选型，而不是默认「有个 key 就用 Preferences」
- 说清官方写明的关键差异：是否与 UI 状态绑定、是否适合大量数据、线程 / 进程、持久化时机、查询能力
- XML 模式 Preferences 在需要落盘时调用 `flush`；GSKV 模式按官方说明实时落盘，不要把两套时机混写
- 重 IO、大数据量同步创建 / 持久化、关系型大数据查询，按官方建议避开主线程 / UI 线程卡顿
- 多进程场景核对 Preferences 存储模式：默认 XML 不支持多进程；API version 18 起可评估 GSKV
- 改动后让 Agent 回传选型结论、落盘路径与自检表，并在真机 / 模拟器上核对重启后的数据

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 应用重启后要恢复上次的 UI 状态（如开关、选中项） | 用 PersistentStorage（V1，配合 AppStorage）；V2 工程按官方评估 PersistenceV2 |
| 保存字体大小、夜间模式等应用配置，并在应用内多处读取 | 用 Preferences；数据量保持轻量 |
| 业务数据没有复杂关系，按 key 存取即可（商品名与价格、工号与是否出勤） | 用键值型数据库 |
| 数据之间有较强对应关系，需要按条件查询、事务或 SQL（学生成绩、雇员信息） | 用关系型数据库 |
| Agent 把 Preferences 当列表库、把 PersistentStorage 当业务存储，或 XML 模式漏 `flush` | 按本工作流重做选型与落盘 |
| 多进程读写同一份首选项，出现损坏或丢数据 | 核对是否仍在用默认 XML；API 18+ 再评估 GSKV |
| 密码、Token 等短敏感数据被写进 Preferences 明文 | 官方说明 Preferences 不支持加密存储；短敏感数据对照 Asset Store Kit，不要扩写成另一套方案 |

不适合本工作流单独解决的情况：状态管理 V1 / V2 装饰器选型本身、跨设备分布式同步的完整方案、以及文件沙箱目录规划。那些决定之后，再回到这里处理「这份数据该进哪一种持久化」。状态装饰器见 [状态管理工作流](./arkts-state-management-v1-v2.md)；大数据查询若要放到 TaskPool，见 [并发工作流](./arkts-concurrency-taskpool-worker.md)。

---

## 步骤

### Step 1: 先确认工程 API 版本、数据形态与持久化诉求

人工先确认这些事实，再让 Agent 改代码：

1. 工程实际使用的 API 版本。下文凡是写了「API version ×」的说明，都以这个版本为准。
2. 这次要落盘的数据本质是：
   - **UI 状态**：希望重启后界面回到上次样子，并且要跟状态变量联动；
   - **应用配置**：轻量键值，多处读取，例如字体大小、夜间模式；
   - **业务数据、关系少**：按 key 存取，没有复杂表关系；
   - **业务数据、关系强**：多字段、按条件查、可能要事务或 SQL。
3. 数据量大概多少：是否接近 PersistentStorage 的小于 2KB、Preferences 建议的不超过 50MB、单条 RDB 建议不超过 2M 等官方上限。
4. 是否多进程访问同一份数据；是否必须在杀进程后立刻还能读到刚写入的值。
5. 现有代码里是否已有 `PersistentStorage`、`PersistenceV2`、`preferences`、`distributedKVStore`、`relationalStore`，避免同一份业务数据混进两套机制却不说明。

官方定位（摘要）：

- 「应用数据持久化概述」把 HarmonyOS 标准系统的典型存储形态列为：**用户首选项、键值型数据库、关系型数据库**。
- PersistentStorage 不在上述概述的三种形态里，它属于状态管理：持久化选定的 **AppStorage** 属性，保证重启后这些 UI 状态与关闭时相同。
- FAQ 把 PersistentStorage、Preferences、KV-Store、RelationalStore 放在同一张选用表里对照，开发时按该表加各机制自己的指南一起看。

**给 Agent 的提示**：

```markdown
先不要改代码。根据已打开的文件和我补充的工程 API 版本，列出：

1. 工程 API 版本
2. 这次要落盘的是 UI 状态、应用配置、关系较少的业务键值，还是有复杂关系的业务数据
3. 预估数据量、是否多进程、是否要求写入后立刻落盘
4. 现有代码是否已使用 PersistentStorage / PersistenceV2 / preferences / distributedKVStore / relationalStore
5. 是否有密码、Token 等短敏感数据被放进普通配置存储

工程 API 版本：[填写]。不确定的地方标出来，不要猜，也不要把 Android SharedPreferences / SQLite 心智直接套过来。
```

---

### Step 2: 四种机制的定位、对比与选型

#### 对比表（依据官方 FAQ 选用表，以及各机制指南里写明的差异）

FAQ 对照了介绍、适用场景、是否支持加密、限制条件。FAQ 还写 Preferences「数据是同步存储的」。当前 Preferences 指南把落盘拆成 XML 与 GSKV 两套时机：XML 模式需要时调用 `flush`，GSKV 模式实时落盘。下表按现行指南写这两套时机。某机制的指南没写的维度，标「官方该对比未写」，缺的内容保持空白。

| 维度 | PersistentStorage | 用户首选项（Preferences） | 键值型数据库（KV-Store） | 关系型数据库（RelationalStore） |
|------|-------------------|---------------------------|--------------------------|--------------------------------|
| 定位 | 持久化存储 UI 状态，通常和 AppStorage 配合；把选定的 AppStorage 数据写入磁盘，使重启后的值与关闭时相同 | 存储应用设置的轻量级机制；数据以键值对保存。FAQ 写明适用于少量结构化数据 | 非关系型数据库，以「键值」对组织、索引和存储，「键」是唯一标识符 | 基于 SQLite，适用于包含复杂关系数据的场景 |
| 数据形态 | 与 AppStorage 双向同步的属性；允许简单类型、可 JSON 重构的对象等（见 PersistentStorage 指南） | Key-Value。概述写明默认以文本形式保存在设备中，使用时全量加载到内存；API version 18 起可选 GSKV，数据以二进制形式存储 | 键值对；适合数据关系和业务关系较少的业务数据 | 以行和列存储；支持增删改查，也可运行自定义 SQL |
| 是否与 UI 状态绑定 | **是**。持久化和读回 UI 都依赖 AppStorage；UI 和业务逻辑不直接访问 PersistentStorage，只访问 AppStorage | 官方未把它定义为 UI 状态绑定机制 | 官方未把它定义为 UI 状态绑定机制 | 官方未把它定义为 UI 状态绑定机制 |
| 是否适合大量数据 | **否**。适用于小于 2KB 的轻量数据；大量数据应改用数据库 API | **否**。概述写明不适合存储大量数据；XML 模式建议存储不超过 50MB | 官方给出的是单条 Key / Value 上限，以及每应用最多同时打开 16 个库；未把它写成「大量关系数据」方案 | 面向复杂关系与较大业务数据；单条建议不超过 2M，否则可能插入成功但读取失败 |
| 线程 | 写入磁盘在 **UI 线程同步执行**；大量本地读写会影响 UI 渲染 | XML 模式：数据量较大时，同步创建 Preferences 和持久化会成为耗时操作，不建议在主线程使用，否则可能 `appfreeze` | 事件回调中不允许阻塞操作，例如修改 UI 组件 | 大数据量查询可能导致耗时长甚至应用卡死；官方建议在 **TaskPool** 中查询 |
| 进程 | 官方 PersistentStorage 指南未写多进程模型 | 默认 **XML** 模式无法保证进程并发安全，不支持多进程。**API version 18** 起可选 **GSKV**，支持多进程并发读写 | 官方该对比未写「多进程读写模型」 | 官方写明：同一时间只能有一个写操作；不同 Context 即使用同一库名也会得到多个数据库 |
| 持久化时机 | AppStorage 中已持久化属性的变更会同步写入本地磁盘；须在 UI 实例初始化成功后（`loadContent` 回调）才能调用 | XML：操作主要在内存，需要时调用 `flush` 落盘。GSKV（API 18+）：操作实时落盘 | 开发步骤是 `put` / `get` / `delete`；该指南未描述类似 Preferences 的 `flush` | **没有显式 flush**；数据插入即保存在持久化文件 |
| 查询能力 | 通过 AppStorage 按属性名访问，不是数据库查询 | 按 Key 做 `has` / `get` 等轻量读写 | 按 Key `get`；适合无复杂关系模型的数据 | 谓词查询、`querySql`、自定义 SQL；还支持 FTS 全文检索 |
| 是否支持加密 | FAQ：不涉及 | FAQ 与 Preferences 指南：不支持。需要加密时应先加密，再以 `Uint8Array` 存入 | 支持，见数据库加密文档；`encrypt` 在创建时确定，不可修改 | 支持，见数据库加密文档；从 API version 22 起可通过 `rekeyEx` 调整加密属性 |
| 典型适用 | 需要持久化 UI 状态；须在 UI 实例初始化后操作；希望重启后恢复上次状态 | 应用配置、快速读写、应用内多处共享、个性化设置（字体大小、夜间模式） | 无复杂关系模型，例如商品名与价格、工号与今日是否出勤 | 有较强对应关系，例如班级学生的姓名 / 学号 / 各科成绩，或雇员的姓名 / 工号 / 职位 |

PersistentStorage 补充边界（指南原文）：

- 存储路径为 **module 级别**。多个 module 使用相同 key 时，数据归属到最先使用 PersistentStorage 的 module。
- 存储路径在应用第一个 ability 启动时确定。若某 ability 可被不同 module 拉起，有多少种启动方式，就会有多少份数据副本。
- 因耦合 AppStorage、且跨 module 使用会出问题，官方**推荐**用 PersistenceV2 的 `globalConnect` 替换 `persistProp`。
- 不允许嵌套对象（对象数组、对象的属性是对象等），因为框架无法检测这类变化并写回。
- 应避免持久化大型数据集，以及持久化经常变化的变量。
- 在调用 `persistProp` / `persistProps` **之前**用 AppStorage 接口写入同名属性，会覆盖上次落盘的值。这是官方反例。

Preferences 补充边界：

- 每个文件唯一对应一个 Preferences 实例，实例缓存在内存中，直到主动移除或删除该文件。
- Key 为 string，非空且长度不超过 1024 字节；string 类型 Value 使用 UTF-8，可为空，非空时不超过 16MB。
- 默认 XML：通用性强、支持跨平台；推荐用于单进程、小数据量。
- GSKV：API version 18 起提供；不支持跨平台；使用前调用 `isStorageTypeSupported`。选定某种模式并 `getPreferences` 之后，不允许中途切换。
- `deletePreferences` 不允许与其他接口多线程、多进程并发调用。
- 调用 `removePreferencesFromCache` 或 `deletePreferences` 后，已订阅的数据变更会取消，重新 `getPreferences` 后需要重新订阅。

KV-Store 补充边界：

- 设备协同库：每条 Key ≤ 896 Byte，Value < 4 MB。
- 单版本库：每条 Key ≤ 1 KB，Value < 4 MB。
- `kvStoreType` 不填时，默认创建多设备协同数据库。
- 概述写明：KV-Store 在分布式场景中降低了版本兼容与同步冲突处理的复杂度，相比关系型数据库更容易做到跨设备跨版本兼容。

RDB 补充边界：

- 默认日志方式 WAL，默认落盘方式 FULL。
- 常驻 4 个读连接和 1 个写连接；读连接可动态扩充，写连接不扩充。
- 应用卸载完成后，数据库文件及临时文件会被自动清除。
- 查询结束后及时 `ResultSet.close()`。
- 大数据量查询建议：单次不超过 5000 条、在 TaskPool 中查询、SQL 尽量简洁、分批查询。

#### 选型规则（可直接写进 Agent 上下文）

1. **只为恢复 UI 状态，且数据是轻量状态属性** → PersistentStorage（V1 + AppStorage）。V2 工程按官方评估 PersistenceV2，不要继续把业务库塞进 PersistentStorage。
2. **应用配置、轻量键值、单进程小数据** → Preferences 默认 XML；需要落盘时 `flush`。
3. **多进程读写首选项，且工程 API ≥ 18、平台支持 GSKV** → Preferences GSKV；先 `isStorageTypeSupported`。
4. **业务键值、关系少、可能还要跨设备兼容** → KV-Store；本地单版本场景在 `getKVStore` 时显式考虑 `SINGLE_VERSION`，不要忽略「不填则默认多设备协同」。
5. **多字段、按条件查、事务或 SQL** → RDB。
6. **PersistentStorage 扛不住的大量数据** → 官方建议改用 `@ohos.data.relationalStore`。
7. **短敏感数据（密码、Token 等）** → 不要明文放进 Preferences；对照 Asset Store Kit（不超过 1KB 的短敏感数据），本工作流不展开其 API。

#### 其他存储方式（只作对照，不展开）

- **PersistenceV2**：V2 的 UI 状态持久化。API version 12 起支持。`globalConnect` 自 API version 18 起支持，存储路径为应用级别。须在 UI 线程、且 `loadContent` 之后调用。官方写明：若对持久化时机有较强诉求，建议用 Preferences；**不允许混用 PersistenceV2 和 Preferences**，因为 Preferences 中的数据没有状态变量信息，反序列化后不能触发 PersistenceV2 的自动存储。
- **分布式键值数据库**：KV-Store 的实现模块是 `distributedKVStore`。跨设备同步、单版本与设备协同的细节见官方「键值型数据库跨设备数据同步」，本工作流只要求本地持久化时认清 Key / Value 上限与默认库类型。
- **Asset Store Kit**：面向不超过 1KB 的短敏感数据，加解密在安全环境中完成；官方明确它不是通用存储，不适合大量数据或高性能读写。
- **应用文件**：概述写明持久化也可以走文件。图片、媒体、日志等通用长期文件走应用沙箱 `filesDir` 等路径，不要塞进 Preferences。`cacheDir` 可能被系统清理，不要存重要数据。

**给 Agent 的提示**：

```markdown
在 [工程 / 模块] 为 [数据说明] 选择持久化方案。工程 API 版本：[填写]。

选型结论先写清楚，再改代码：
- UI 状态、轻量、要跟界面联动 → PersistentStorage（或 V2 的 PersistenceV2）；不要当业务库
- 应用配置、轻量键值 → Preferences；写明 XML 还是 GSKV
- 业务键值、关系少 → KV-Store；写明 SINGLE_VERSION 还是默认的设备协同
- 复杂关系、条件查询、SQL / 事务 → RDB
- 大量数据不要放 PersistentStorage；Preferences 不要当数据库
- 短敏感数据不要明文进 Preferences
- 不要混用 PersistenceV2 与 Preferences 存同一份要自动持久化的状态

改完后列出：选型理由、用到的官方 API 名称、存储模式或库类型、以及容量/进程相关风险。
```

---

### Step 3: 落盘时机、线程进程红线与常见误用

只列官方有依据的误用。官方没写的「最佳实践」不要编。

#### 误用 1：把 Preferences 当数据库

官方依据：概述写明 Preferences 用于配置信息，全量加载到内存，不适合大量数据；FAQ 写明它是轻量级、面向少量结构化数据。XML 模式建议不超过 50MB，且内存随数据量增长。

不要：用 Preferences 存商品列表、聊天记录、需要按条件筛选的业务表。

#### 误用 2：把 PersistentStorage 当业务存储

官方依据：FAQ 与 PersistentStorage 指南都把它定位为 UI 状态持久化；适用于小于 2KB；大量数据应改用数据库 API。它还与 AppStorage 耦合，跨 module 会有多份副本问题。

不要：把订单、消息列表、频繁刷新的业务对象丢进 `persistProp`。

#### 误用 3：在 UI 线程 / 主线程做重 IO 或大数据量同步持久化

官方依据：

- PersistentStorage 写磁盘在 UI 线程同步执行，大量数据会影响 UI 渲染。
- Preferences XML 模式在数据量较大时，同步创建实例和持久化不建议在主线程，否则可能 `appfreeze`。
- RDB 大数据量查询可能导致耗时长甚至应用卡死，建议在 TaskPool 中查询。
- KV-Store 事件回调中不允许阻塞操作，例如修改 UI 组件。

#### 误用 4：忽略 flush / 落盘

官方依据：

- Preferences **XML** 模式：`put` / `delete` 后数据在内存，需要时调用 `flush` 才写入持久化文件。订阅 `change` 时，也是在执行 `flush` 之后才回调。
- Preferences **GSKV** 模式：实时落盘，无需为落盘调用 `flush`。API 参考同时写明：GSKV 下仍建议在进程退出时手动调用一次 `flush`，把数据缓存页写入磁盘，以减少下次 `getPreferences` 的恢复耗时。
- RDB：**没有显式 flush**，插入即保存到持久化文件。不要给 RDB 编一套 Preferences 式 `flush`。
- PersistentStorage：已持久化属性在 AppStorage 中变更后会同步写盘；但必须在 `loadContent` 回调之后调用，过早调用会失败。

#### 误用 5：多实例 / 多进程读写冲突

官方依据：

- Preferences 默认 XML：无法保证进程并发安全，可能文件损坏和数据丢失，不支持多进程。API 参考同样写明首选项无法保证进程并发安全。
- GSKV（API 18+）：支持多进程并发读写。
- `deletePreferences` 不得与其他接口多线程、多进程并发。
- 每个 Preferences 文件对应一个实例；删库或移出缓存后必须重新获取实例并重新订阅。
- RDB：同一时间只能有一个写操作；不同 Context 使用相同数据库名会得到多个数据库。
- PersistentStorage：多 module 同 key 时数据归最先使用者；ability 多种拉起方式会对应多份副本。

#### 误用 6：PersistentStorage 初始化顺序错误

官方反例：在 `persistProp` 之前调用 `AppStorage.setOrCreate` 等同名属性，会把上次落盘值覆盖掉。正确顺序是先 `persistProp`，再按需决定是否覆盖。

#### 代码对照示例

正例：配置项走 Preferences XML，写入后 `flush`；UI 轻量状态走 PersistentStorage，且在 `loadContent` 之后初始化。

```ts
import { preferences } from '@kit.ArkData';
import { common } from '@kit.AbilityKit';

async function saveNightMode(context: common.UIAbilityContext, enabled: boolean): Promise<void> {
  const store = preferences.getPreferencesSync(context, { name: 'appConfig' });
  store.putSync('nightMode', enabled);
  // XML 模式：put 只写入内存中的 Preferences 实例，需要落盘时调用 flush
  await store.flush();
}

// EntryAbility 中：PersistentStorage 必须在 loadContent 回调里调用
// windowStage.loadContent('pages/Index', (err) => {
//   if (err.code) { return; }
//   PersistentStorage.persistProp('aProp', 47);
// });
```

常见反例（不要生成）：

```ts
// 反例 1：把业务列表 JSON 塞进 Preferences，当数据库用
// dataPreferences.putSync('productList', hugeJson); // 官方定位是轻量配置，且会全量加载到内存

// 反例 2：XML 模式 put 之后不 flush，进程被杀后配置丢失
// dataPreferences.putSync('nightMode', true);

// 反例 3：在 loadContent 之前调用 PersistentStorage.persistProp → 持久化失败

// 反例 4：persistProp 之前先 AppStorage.setOrCreate 同名 key → 覆盖上次落盘值

// 反例 5：默认 XML Preferences 在多进程里读写 → 官方写明不支持，可能损坏文件

// 反例 6：KV-Store 的 dataChange 回调里直接改 UI 组件 → 官方禁止回调中的阻塞操作，例如修改 UI

// 反例 7：RDB 查询后不关闭 ResultSet → 官方要求及时 close 释放内存
```

关系型查询后关闭结果集（示意，完整写法以官方指南为准）：

```ts
import { relationalStore } from '@kit.ArkData';

async function queryAndClose(store: relationalStore.RdbStore): Promise<void> {
  const predicates = new relationalStore.RdbPredicates('EMPLOYEE');
  const resultSet = await store.query(predicates, ['ID', 'NAME']);
  while (resultSet.goToNextRow()) {
    const name = resultSet.getString(resultSet.getColumnIndex('NAME'));
    // 使用查询结果
  }
  resultSet.close();
}
```

**给 Agent 的提示**：

```markdown
在 [文件] 实现 [数据] 的持久化。工程 API 版本：[填写]。选型结论：[PersistentStorage / Preferences XML / Preferences GSKV / KV-Store / RDB]。

必须遵守：
- Preferences 只存轻量配置；XML 模式在需要落盘时 flush；GSKV 不要按 XML 的「必须 flush 才落盘」来写，但进程退出时可按 API 参考建议再 flush 一次缓存页
- PersistentStorage 只存轻量 UI 状态；loadContent 之后再 persistProp；不要在 persist 之前用 AppStorage 覆盖同名 key
- 不要在 UI/主线程做官方已警告的重同步持久化或大数据查询
- XML Preferences 不用于多进程；多进程先核对 API 18+ 与 GSKV 支持情况
- KV 回调里不要改 UI；RDB 同一时间一个写操作；查询结束 close ResultSet
- RDB 不要编造 flush；KV 指南没写的落盘 API 不要编
- 不要编造未在官方文档出现的 API、容量上限或版本号

改完后列出：落盘时机、线程/进程约束、以及自检表勾选结果。
```

---

### Step 4: 给编码 Agent 的提示词与验证清单

#### 可复制的上下文约束提示词模板

```markdown
你在鸿蒙（HarmonyOS / ArkTS）工程里实现或修改应用数据持久化。先读上下文，再改代码。

## 工程约束
- 工程 API 版本：[填写，例如 12 / 18 / 22 / …]
- 数据种类：[UI 状态 / 应用配置 / 业务键值 / 关系型业务数据 / 短敏感数据]
- 选型结论：[PersistentStorage / PersistenceV2 / Preferences XML / Preferences GSKV / KV-Store / RDB / Asset Store Kit 仅短敏感]
- 进程模型：[单进程 / 多进程]；多进程时 Preferences 不得默认走 XML
- 落盘要求：[允许稍后 flush / 必须写入后即可在重启后读到]
- 数据量：[是否 <2KB、是否可能超过 Preferences 建议的 50MB、单条是否可能超过 RDB 建议的 2M]

## 必须遵守的规则
1. 不要把 Android SharedPreferences、SQLite 或「有 key 就存」的心智直接搬过来
2. 先区分 UI 状态、配置、业务数据，再选 PersistentStorage / Preferences / KV-Store / RDB
3. PersistentStorage 与 AppStorage 绑定，只适合轻量 UI 状态；小于 2KB；UI 线程同步写盘；loadContent 之后才能调用
4. Preferences 面向轻量配置；默认 XML 须 flush 才落盘，且不支持多进程；GSKV 自 API version 18，实时落盘并支持多进程
5. Preferences Key ≤1024 字节，string Value ≤16MB，XML 建议总量 ≤50MB；不支持加密存储
6. KV-Store 适合无复杂关系的业务键值；注意单条 Key/Value 上限、最多同时打开 16 个库、回调中禁止阻塞改 UI
7. RDB 适合复杂关系与条件查询；插入即落盘、无 flush；单写；ResultSet 用完 close；大数据查询走 TaskPool，单次建议不超过 5000 条
8. 官方建议大量数据不要放 PersistentStorage，应改用关系型数据库 API
9. PersistenceV2 与 Preferences 不允许混用同一份要自动持久化的状态数据
10. 不要编造未核对的 API、版本能力、容量上限或命令

## 权限与协作边界（表述要准确）
- 模型能力、Agent 能力、默认权限与审批是不同的事，不要混为一谈
- Agent 可以自主排查现有存储用法、对照官方边界改代码、补 flush / close、纠正选型
- 涉及删除用户数据、清库、deletePreferences / deleteKVStore / deleteRdbStore、迁移线上或用户侧已有数据等关键操作，须人工确认后再执行；这不等于 Agent 不能先给出影响范围、回滚办法与自检结果，也不等于 Agent 不能自主改业务代码

## 回传自检表（必须逐条回答）
- [ ] API 版本与选型理由（四种机制里选了哪一种，为什么不是另外三种）
- [ ] 是否与 UI 状态绑定；若绑定，是否走 AppStorage / PersistenceV2，而不是业务库接口冒充状态
- [ ] 数据量是否落在官方建议范围内
- [ ] Preferences 的存储模式（XML / GSKV）与 flush 时机
- [ ] 是否避开 UI/主线程上的官方已警告重操作
- [ ] 多进程场景是否仍误用 XML Preferences
- [ ] KV 库类型（单版本 / 设备协同）与回调是否改 UI
- [ ] RDB 是否 close ResultSet；是否误加了 flush
- [ ] 列出改动文件与用到的官方 API 名称（不要编造）
- [ ] 哪些步骤已自主完成，哪些删库/清数据/迁移待人工确认
```

#### 验证步骤

1. **选型核对**。对照官方 FAQ 表与概述：配置不要进 RDB 除非确有查询需求；业务列表不要进 Preferences；UI 状态不要进 KV 却又期望自动刷新界面。
2. **落盘与重启**。写入后按该机制的官方时机落盘（XML Preferences 要 `flush`），杀进程再启动，确认读到的是新值。
3. **PersistentStorage 时机**。确认 `persistProp` 发生在 `loadContent` 回调之后；重启后 UI 恢复上次状态。
4. **线程与卡顿**。大数据 Preferences 同步接口、RDB 大批量查询，确认没有放在官方不建议的主线程路径上；卡顿场景按官方改到 TaskPool 等建议路径。
5. **多进程（若有）**。默认 XML 不得作为多进程方案；若用 GSKV，确认 API ≥ 18 且 `isStorageTypeSupported` 为 true。
6. **资源释放**。RDB 查询后 `ResultSet.close()`；KV 不用时 `closeKVStore`。
7. **破坏性操作**。`deletePreferences`、`deleteKVStore`、`deleteRdbStore` 仅在人工确认后执行；执行后确认不能再使用已删除实例。

**给 Agent 的提示**：

```markdown
不要声称持久化改造已经完成。请列出：

- 改了哪些文件
- 最终选型（PersistentStorage / Preferences XML 或 GSKV / KV-Store / RDB）及为什么
- 落盘时机：是否 flush、是否 GSKV 实时落盘、RDB 是否按「插入即保存」理解
- 线程与进程约束如何落实
- 编译是否通过；若未实际编译，明确说明
- 我应在真机/模拟器上做哪些操作（写入、杀进程、重启、必要时的多进程），预期看到什么
- 哪些删库、清数据、迁移操作需要我人工确认

不要编造未在官方文档出现的 API、版本号、容量上限或命令。
```

---

## 验收

- [ ] 已确认工程 API 版本；GSKV（API version 18）、PersistenceV2（API version 12）、`globalConnect`（API version 18）、RDB `rekeyEx`（API version 22）等带版本标记的能力均按该版本理解
- [ ] 已区分 UI 状态、应用配置、业务键值与关系型业务数据，没有用一种机制包打天下
- [ ] PersistentStorage 仅用于轻量 UI 状态，且在 `loadContent` 之后初始化；未在 persist 之前用 AppStorage 覆盖同名属性
- [ ] Preferences 未当数据库使用；XML 模式在需要持久化时调用了 `flush`；未在多进程中使用默认 XML
- [ ] 若使用 GSKV，已确认 API version 18+ 且平台支持；未中途切换存储模式
- [ ] KV-Store 用于无复杂关系的键值数据；单条 Key / Value 未超官方上限；回调中未修改 UI
- [ ] RDB 用于有关系、需查询的数据；未添加官方不存在的 flush；`ResultSet` 已关闭；写操作符合「同一时间一个写」
- [ ] 大量数据未放入 PersistentStorage；Preferences 数据量符合轻量建议
- [ ] 短敏感数据未以明文配置项方式塞进 Preferences（若涉及，已对照 Asset Store Kit 的定位）
- [ ] PersistenceV2 与 Preferences 未混用同一份要自动持久化的状态
- [ ] 真机或模拟器上验证过写入、落盘与重启读取
- [ ] 回传内容区分了 Agent 已自主排查项与待人工确认的删库 / 清数据 / 迁移，没有把「关键操作须人确认」写成 Agent 不能自主改代码
- [ ] 文档与代码中没有本次未核对的 API、版本号、容量上限或命令

---

## 相关资源

选用与概述：

- [PersistentStorage、Preferences、键值型数据库、关系型数据库的区别及适用场景](https://developer.huawei.com/consumer/cn/doc/doccenter-dev-faq/faqs-local-database-management-53)：官方对照表（定位、场景、加密、限制）
- [应用数据持久化概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-data-persistence-overview)：用户首选项、键值型数据库、关系型数据库的形态与适用场景

各机制指南：

- [PersistentStorage：持久化存储UI状态](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-persiststorage)：与 AppStorage 的关系、类型限制、2KB 与 UI 线程、`loadContent` 时机
- [PersistenceV2: 持久化存储UI状态](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-persistencev2)：V2 UI 状态持久化、`globalConnect`、与 Preferences 不得混用
- [通过用户首选项实现数据持久化 (ArkTS)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/data-persistence-by-preferences)：XML / GSKV、flush、容量与多进程约束
- [通过键值型数据库实现数据持久化 (ArkTS)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/data-persistence-by-kv-store)：适用场景、Key / Value 上限、回调约束
- [通过关系型数据库实现数据持久化 (ArkTS)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/data-persistence-by-rdb-store)：SQLite、查询建议、无 flush、ResultSet 关闭
- [数据库加密 (ArkTS)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/data-encryption)：KV 与 RDB 的加密能力

对照（不展开）：

- [Asset Store Kit简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/asset-store-kit-overview)：短敏感数据安全存储，不是通用业务库
- [应用数据持久化概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-data-persistence-overview) 已说明持久化也可通过文件完成；文件目录见应用文件相关指南
