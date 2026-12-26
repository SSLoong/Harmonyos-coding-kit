# 应用文件访问：应用沙箱目录、用户文件与 FilePicker / PhotoViewPicker 的选用边界

**让编码 Agent 先分清应用沙箱内的自有文件与用户文件边界，再按官方路径选型 Picker 或（在设备与 API 满足时）公共目录授权，并守好 URI 临时权限与持久化授权链路**

> 作者：Loong (SSLoong) | 日期：2026-12-26

编码 Agent 接鸿蒙「读文件 / 存文件 / 选图 / 发附件」需求时，常见的错误不是「会不会调 `open`」，而是把 Android 的 `READ_EXTERNAL_STORAGE` 或随意拼接公共路径的心智原样搬过来：在沙箱外硬编码 `/data/...` 或 `file://docs/...` 路径字符串；把用户相册当成应用 `filesDir` 直接 `listFile`；用 `cacheDir` 存用户下载的长期文档；在 Picker 回调里立刻 `openSync(uri)` 却不保存 URI 到可重入的触发点；以为 Picker 返回的 URI 永久有效，却在应用退后台或重启后访问失败；把已废弃的 `picker.PhotoViewPicker` 与 `photoAccessHelper.PhotoViewPicker` 混用；需要「最近打开」却不走 `fileShare.persistPermission` / `activatePermission`；或在手机端照搬 2in1 才支持的 `Environment.getUserDownloadDir()` + 公共目录权限模型。

本工作流约定：先确认工程 API 版本与设备形态，并判断目标是**应用私有文件**还是**用户文件（含公共目录）**；应用文件一律通过 Context 获取沙箱路径并用 `fileIo`（`@kit.CoreFileKit`）访问；用户文件优先走系统 Picker（`DocumentViewPicker`、`photoAccessHelper.PhotoViewPicker`、`AudioViewPicker` 等），理解临时 URI 授权边界，按需走持久化授权；仅在官方写明支持的设备与 API 上评估公共目录路径 + 用户授权；最后把可复制的上下文约束和验收清单交给编码 Agent。

下文的沙箱目录、Picker 行为、URI 与 `fileShare` 持久化链路均来自华为 HarmonyOS 官方文档核对。工程 API 版本与目标设备未确认时，不要随意使用带版本标记或「仅 2in1 / 仅 Phone」的选项，也不要编造权限名、错误码或「全设备通用」结论。

---

## 目标

- 改动前确认工程 API 版本与典型设备形态，并判断访问的是应用沙箱文件还是用户文件
- 说清官方边界：应用沙箱内应用可读写自有目录；系统路径对应用只读；用户文件需用户授权或由用户通过 Picker 完成选择/保存
- 应用文件路径通过 Context 属性获取（`filesDir`、`cacheDir`、`tempDir`、`preferencesDir`、`databaseDir` 等），禁止拼接未核对的「四级目录之前」路径字符串
- 用户文件默认走 Picker：`DocumentViewPicker` 负责文档类选择与保存；图片/视频用 Media Library Kit 的 `photoAccessHelper.PhotoViewPicker`；Core File Kit 中 `picker.PhotoViewPicker` 自 API 12 起废弃
- 理解 Picker 返回 URI 的**临时**读写权限边界；需要跨重启继续访问时，在官方前提下走 `fileShare.persistPermission` 与启动后 `activatePermission`，并声明 `ohos.permission.FILE_ACCESS_PERSIST`
- 仅在 `canIUse` 通过且官方写明支持的设备上，评估 `Environment` 获取公共目录路径并配合对应公共目录用户授权；手机等形态仍以 Picker 为主路径
- 改动后让 Agent 回传选型结论、目录/URI 处理、权限声明与自检表，并在真机走通选择、读写、退后台与（若需要）重启后访问

---

## 适用场景

| 场景 | 说明 |
|------|------|
| 应用内日志、导出副本、离线包、用户会话内生成的私有数据 | 应用沙箱 `filesDir`（长期）或 `tempDir`（仅用即弃）；用 `fileIo` 读写 |
| 可再生的图片缓存、网络响应缓存 | `cacheDir`；须容忍系统或用户清理，读取前判断文件是否仍在 |
| Preferences / RDB 等机制自带的落盘目录 | `preferencesDir`、`databaseDir`；业务结构化数据见 [持久化工作流](./data-persistence-preferences-kv-rdb.md)，本工作流管「通用文件」与沙箱路径 |
| 用户从系统选择一份文档、压缩包、下载目录里的文件发附件/导入 | `picker.DocumentViewPicker` + `select()`；无需为 Picker 接口本身申请权限 |
| 用户从图库选择图片/视频分享、上传、编辑 | `photoAccessHelper.PhotoViewPicker` + `select()`；读取音频用 `AudioViewPicker`（官方指南说明） |
| 用户指定路径保存下载结果、导出文件 | `DocumentViewPicker.save()` 等；保存操作官方写明无需申请权限 |
| 文档类「最近打开」，应用重启后仍打开同一用户文件 | Picker 临时授权后，在仍有效且授权方允许时 `fileShare.persistPermission`，重启后 `checkPersistentPermission` + `activatePermission` |
| Agent 想直接遍历公共 Download/文档目录 | 默认**不要**：优先 Picker；仅当官方 `request-dir-permission` 写明设备与 API 支持时再评估 `Environment` + 公共目录用户授权 |
| Web 组件上传文件 / 选图 | `onShowFileSelector` 中自行拉起 `DocumentViewPicker` 或 `photoAccessHelper.PhotoViewPicker`，`return true` 接管默认 UI |

不适合本工作流单独兜住的情况：Media Library 全量相册管理、`getAssets` / `createAsset` 等需单独对照权限列表的能力；跨应用文件分享 Extension 完整实现；端云文件同步与分布式 `distributedFilesDir` 细节。那些以专项指南为准，再回到这里处理「沙箱 vs 用户文件 vs Picker」选型。

---

## 步骤

### Step 1: 确认 API 版本、数据归属与访问形态

人工先确认这些事实，再让 Agent 改代码：

1. 工程实际使用的 **API 版本**（影响废弃接口、目录选择选项、公共目录能力等）。
2. 目标设备形态：**Phone / Tablet / 2in1 / TV** 等（官方不少 Picker 选项标注「仅 Phone」「仅 2in1」或从某 API 起支持 tablet）。
3. 这次要访问的数据归属：
   - **应用文件**：仅本应用使用，卸载随应用清理 → 沙箱 + Context 路径；
   - **用户文件**：归登录用户所有（图库、文档、下载等）→ Picker 或（限定设备）公共目录授权。
4. 是一次性导入/分享，还是需要**历史记录 / 最近打开**跨会话访问（决定要不要持久化 URI 授权）。
5. 现有代码是否已混用沙箱路径与用户 URI、是否硬编码路径、是否使用废弃的 `picker.PhotoViewPicker`。

官方分类（摘要）：

- **应用文件**：所有者应用；位于应用文件目录，属于应用沙箱目录的一部分；系统文件对应用只读。
- **用户文件**：所有者用户；内置/外置存储；创建、访问、删除需提前获取用户授权，**或由用户操作完成**（Picker 即后者）。
- 应用若需访问用户文件，沙箱指南写明应参考用户文件使用指导，而不是直接窥视其他应用或用户目录物理路径。

**给 Agent 的提示**：

```markdown
先不要改代码。根据已打开文件和我补充的信息，列出：

1. 工程 API 版本与主要目标设备形态
2. 数据是应用私有文件还是用户文件；一次性还是跨重启继续访问
3. 是否已使用 Context 路径或硬编码路径；是否已有 Picker / fileShare 代码
4. 是否误用 picker.PhotoViewPicker（Core File Kit 废弃接口）

不确定的设备能力用 canIUse 标出，不要猜 Android Scoped Storage 行为。
```

---

### Step 2: 应用沙箱目录与自有文件读写

#### 沙箱边界（依据「应用沙箱目录」「应用文件概述」）

- 应用沙箱是隔离机制，应用可见范围即「应用沙箱目录」：应用文件目录 + 少量只读系统文件。
- 应用**只能**在应用文件目录下保存和处理自有文件；需要用户文件时走用户文件链路。
- **禁止**直接使用文档图中「四级目录之前」的目录名拼路径字符串；应通过 **Context** 获取路径（含 `filesDir`、`cacheDir`、`tempDir`、`preferencesDir`、`databaseDir`、`bundleCodeDir`、`distributedFilesDir` 等）。
- `bundleCodeDir` 存放 HAP 资源包等：**不能**靠拼接路径读资源，应使用资源管理接口。
- ApplicationContext 与 UIAbilityContext / ExtensionContext 分别对应 **App 级**与 **HAP 级**目录；HAP 目录下文件随 HAP 卸载删除（见沙箱目录与 Stage 包结构说明）。

#### 常用目录对照（依据沙箱目录表 1 与存储体验规范摘要）

| 目录 | Context 属性 | 典型用途 | 生命周期 / 清理 |
|------|----------------|----------|-----------------|
| files | filesDir | 长期保存的私有文件（日志、媒体副本、用户持久数据副本） | 随应用卸载清理；系统不主动清 |
| cache | cacheDir | 可再生缓存（图片缓存、离线缓存） | 超配额或空间紧张时系统可清理；勿存重要数据 |
| temp | tempDir | 运行期临时文件 | 应用退出后清理 |
| preferences | preferencesDir | 首选项机制落盘文件 | 随应用卸载；大量配置用 Preferences API，见持久化工作流 |
| database | databaseDir | 分布式数据库相关文件 | 仅数据库机制；随应用卸载 |
| distributedfiles | distributedFilesDir | 分布式/跨设备文件场景 | 有专项注意事项，勿随意删 `.remote_share` |

#### 读写方式（依据「应用文件访问(ArkTS)」）

- 使用 `@kit.CoreFileKit` 的 `fileIo`（官方文档称 `ohos.file.fs`）进行打开、读写、复制、移动、删除、`listFile` 等。
- 耗时的 `read` / `write` 等建议用**异步**接口，避免阻塞导致问题。
- 错误码 **13900002**（没有此文件或目录）常见原因包括：路径不是沙箱路径、应用沙箱内不存在、接口仅支持沙箱却传入 URI、或 URI 编解码不正确（见文件管理错误码说明）。

**给 Agent 的提示**：

```markdown
在模块 [moduleName] 为 [场景] 读写应用私有文件。

必须遵守：
- 通过 context.filesDir / cacheDir / tempDir 等获取路径，禁止硬编码 /data/storage/...
- 长期用户可见数据放 filesDir；可丢失的缓存放 cacheDir；单次处理中间产物放 tempDir
- 使用 fileIo 官方示例风格；长 IO 用异步接口
- 不要把用户图库路径或公共目录路径当沙箱路径 listFile

改完后列出：选用的 Context 属性、关键 fileIo API、以及卸载/清理语义。
```

---

### Step 3: 用户文件边界与 Picker 选型

#### 用户文件边界（依据「用户文件概述」「选择用户文件」）

- 用户文件归用户所有；应用对其操作需**用户授权**或**用户通过 Picker 操作**完成。
- 通过 **Picker** 访问时：拉起系统界面，由用户选择或保存；**接口本身无需申请权限**。
- Picker 获得的 URI 默认仅**临时**读写权限；应用退出后台后临时权限失效（选择/保存指南中的注意项）。
- 需要持久化权限时，按「授权持久化」通过 `fileShare` 处理，而不是再申请一个「读整个外置存储」式权限替代 Picker。

#### 选择器对照（依据「选择用户文件」与 `@ohos.file.picker`）

| 需求 | 推荐选型 | 说明 |
|------|----------|------|
| 文档类文件（含浏览器下载的图片/文档等「文件类型」）选择与保存 | `picker.DocumentViewPicker` | 对接 FilePicker；`select` / `save` |
| 图片、视频（图库/相册场景）选择 | `photoAccessHelper.PhotoViewPicker` | Media Library Kit；官方写明 Core File Kit 的 PhotoViewPicker **不再演进**，API 9–11 的 `picker.PhotoViewPicker` 自 **API 12 废弃** |
| 音频选择与保存 | `picker.AudioViewPicker` | 对接 AudioPicker |
| Web 上传/选图 | 在 `onShowFileSelector` 中调用上述 Picker，`return true` | 官方 Web 指南示例 |

**何时用 Picker，而不是先申请「用户文件/公共目录」权限**

- 用户**主动选择**一份或若干份文件、或**指定保存位置**的一次性或可重复操作 → **优先 Picker**（官方「选择用户文件」主路径）。
- 应用要在**不支持** `Environment` + 公共目录授权的设备形态上访问用户文档 → **不要**假设能申请目录权限后扫盘；应 Picker 或把副本导入沙箱。
- 需要**长期访问用户明确选过的同一 URI**（如最近打开）→ Picker 获临时权限后，再按 Step 4 持久化；不是替代 Picker 去要全局存储权限。

**PhotoViewPicker 补充（依据「使用 Picker 选择媒体库资源」）**

- 须在 **UIAbility** 界面、由窗口组件触发（指南说明）。
- `select` 返回的 URI 为**只读**权限；可用于读取；**不要**在 Picker 回调里直接使用 URI 打开文件，应保存 URI 后由独立触发打开（指南「指定 URI 读取文件数据」）。
- 保存图片/视频到图库：官方建议**安全控件**或 `PhotoAccessHelper.showAssetsCreationDialog` 等能力；经 Picker `save` 到用户指定目录的文件与图库资源**隔离**，图库中看不到（「保存用户文件」系统隔离说明）。

**DocumentViewPicker 补充**

- 创建实例时可传入 `UIAbilityContext`（指南示例）；选项如 `maxSelectNumber`、`fileSuffixFilters`、`selectMode` 等大量带**设备与 API 版本**说明，未核对前不要写死。
- 文件夹选择、批量授权等依赖 `SystemCapability.FileManagement.UserFileService.FolderSelection` 时，先用 `canIUse` 判断设备能力。

**给 Agent 的提示**：

```markdown
为 [功能] 接入用户文件选择/保存。

必须遵守：
- 文档类：import { picker } from '@kit.CoreFileKit'；DocumentViewPicker.select/save
- 图片/视频：import { photoAccessHelper } from '@kit.MediaLibraryKit'；PhotoViewPicker.select
- 不要用已废弃的 picker.PhotoViewPicker（API 12+ 用 photoAccessHelper）
- 声明 Picker 返回的是临时 URI 权限；保存 URI 到成员变量，在按钮等回调里再 fileIo.open
- 不要编造「Picker 需要 ohos.permission.READ_*」作为主路径

改完后列出：选用的 Picker、选项字段、URI 存放位置与打开时机。
```

---

### Step 4: URI 授权与持久化（官方有说明才写）

#### 临时授权（依据「选择用户文件」「保存用户文件」）

- `select` / `save` 返回的 URI：**临时**读写；应用退后台后失效。
- `save` 时若 `autoCreateEmptyFile` 为 `false`，官方写明除临时读写外还有临时创建和删除权限（以保存指南为准）。

#### 持久化授权（依据「授权持久化」）

适用：应用重启或设备重启后仍要访问**用户曾通过 Picker 选过**且同意授权的文件/目录。

流程摘要：

1. 先用 Picker 获得**仍有效**的临时权限。
2. 在授权方同意被持久化的前提下，调用 `fileShare.persistPermission(policies)`；`PolicyInfo` 含 `uri` 与 `operationMode`（如 `READ_MODE`，可组合读写）。
3. 将 URI 等信息存应用本地（指南示例用 Preferences），**不能**只记 URI 字符串而不做持久化/激活链路。
4. 应用或设备重启后，持久化策略在内存中未自动加载，需 `fileShare.activatePermission` **激活**后才能用。
5. 可用 `fileShare.checkPersistentPermission` 校验；取消用 `revokePermission`。
6. 需要权限 **`ohos.permission.FILE_ACCESS_PERSIST`**；系统能力 `SystemCapability.FileManagement.AppFileService.FolderAuthorization` 可用 `canIUse` 校验。
7. 官方注意：只能对**已获取的临时权限**做持久化，否则报错；应用**卸载会清除**授权，重装需重新授权（指南原文；API 24 起 module 标签保留授权见持久化指南备注，未核对前不在业务里假设默认保留）。

C/C++ 侧对应 `OH_FileShare_PersistPermission` 等（起始版本 12），与 ArkTS `fileShare` 为同一能力族。

**与权限工作流的关系**

- `FILE_ACCESS_PERSIST` 属于需在 `module.json5` 声明并按授权方式处理的权限，见 [应用权限工作流](./app-permissions-system-user-grant.md)。
- Picker 的 select/save **本身**不是这条权限；持久化才是。

**给 Agent 的提示**：

```markdown
为 [最近打开/历史记录] 实现用户文件 URI 跨重启访问。

必须遵守：
- 仅在 Picker 成功且临时权限仍有效时 persistPermission
- 声明 ohos.permission.FILE_ACCESS_PERSIST；启动后 checkPersistentPermission → activatePermission 再 open
- 本地持久化 URI 列表；卸载重装场景按官方说明处理
- 若只需导入副本，可选：临时授权有效期内 copy 到 context.filesDir，不必持久化用户 URI

不要编造 persist 后可跳过 activate，或假设 PhotoViewPicker 与 DocumentViewPicker URI 授权语义完全相同。
```

---

### Step 5: 公共目录直接访问（窄场景，严格按设备与 API）

依据「获取并使用公共目录」：

- `Environment.getUserDownloadDir()`、`getUserDocumentDir()` 等依赖 `SystemCapability.FileManagement.File.Environment.FolderObtain`。
- 官方约束：**当前支持 2in1**；**从 API version 26.0.0 起支持 tablet**。
- 接口**仅获取路径**，不校验访问权限；真正读写需向用户申请对应 **Download / Documents / Desktop** 目录权限（指南指向访问控制文档，具体权限名以权限列表为准）。
- 手机等未在指南支持列表中的形态：**不要**把此路径当作默认方案。

与 Picker 的关系：公共目录仍属用户文件；扫目录读写是**高敏感**窄能力；多数应用仍应 Picker + 可选副本落沙箱。

**给 Agent 的提示**：

```markdown
评估是否使用 Environment 公共目录 API。

先回答：
1. canIUse('SystemCapability.FileManagement.File.Environment.FolderObtain') 预期结果
2. 目标设备是否为官方写的 2in1 或 API 26+ tablet
3. 业务是否必须扫目录而非用户逐份选择

若任一不满足，改回 DocumentViewPicker，并把导入副本放 filesDir。
```

---

### Step 6: 常见误用（只列官方有依据的）

1. **硬编码沙箱或公共物理路径** → 兼容性与 13900002 风险；必须用 Context / 官方 Environment 接口。
2. **用 cacheDir 存用户下载的长期文件或用户离线内容** → 存储体验规范：用户主动保存内容应入 `filesDir`；cache 可被清理。
3. **把 Picker 返回 URI 当永久权限** → 退后台或重启失效；需持久化 + 激活或复制到沙箱。
4. **在 Picker 回调里直接 open URI** → 图库选择指南明确要求先保存 URI 再触发打开。
5. **继续用 `picker.PhotoViewPicker`** → API 12 起废弃，应用 `photoAccessHelper.PhotoViewPicker`。
6. **为选一张图先申请全库读权限替代 Picker** → 用户文件概述要求授权或用户操作；Picker 路径无需为接口申请权限。
7. **在手机端默认 `Environment.getUserDownloadDir` + 扫目录** → 官方设备能力限定 2in1 / API 26 tablet。
8. **未声明 `FILE_ACCESS_PERSIST` 就调用 persistPermission** → 权限校验失败。
9. **对无临时权限的 URI 调用 persistPermission** → 官方写明会报错。
10. **混淆应用文件与用户文件 API** → 沙箱路径用 `fileIo` 直路径；用户 URI 按「用户文件 URI 介绍」方式打开，勿混参类型。

---

### Step 7: 给编码 Agent 的提示词与验证清单

#### 可复制的上下文约束提示词模板

```markdown
你在鸿蒙（HarmonyOS / ArkTS）工程里实现或修改文件访问。先读上下文，再改代码。

## 工程约束
- 工程 API 版本：[填写]
- 主要设备形态：[Phone / Tablet / 2in1 / …]
- 数据归属：应用沙箱私有 / 用户文件（文档 / 图片视频 / 音频）
- 是否需要跨重启访问同一用户 URI：[是/否]

## 必须遵守的规则
1. 应用私有文件：Context 获取 filesDir/cacheDir/tempDir 等 + fileIo；禁止硬编码系统路径
2. 用户文件：优先 DocumentViewPicker / photoAccessHelper.PhotoViewPicker / AudioViewPicker；Picker 接口本身不代替为「存储权限」主路径
3. 废弃 picker.PhotoViewPicker（API 12+）；图库用 Media Library Kit
4. URI 临时权限：退后台失效；长期访问走 fileShare 持久化 + 启动 activate，或复制到沙箱
5. 公共目录 Environment 仅官方支持的设备与 API；否则用 Picker
6. FILE_ACCESS_PERSIST 走 module.json5 声明与权限工作流
7. 不要编造未核对的 API、权限名、错误码或全设备能力

## 回传自检表（必须逐条回答）
- [ ] 沙箱 vs 用户文件选型结论
- [ ] 使用的 Context 属性或 Picker 类型与导包
- [ ] URI 保存位置与 open 触发时机
- [ ] 是否涉及 persistPermission / activatePermission 与权限声明
- [ ] canIUse / 设备限定说明（FolderSelection、FolderObtain 等）
- [ ] 列出改动文件与官方 API 名称
- [ ] 建议的真机验证：选择、读写、退后台、（若需要）冷启动后再打开

## 权限与协作边界
- Agent 可自主实现 Picker、fileIo、fileShare 链路与 module.json5 声明草稿
- 上架敏感的公共目录权限、受限权限以官方列表与人工审批为准
```

#### 验证步骤

1. **沙箱路径**。日志或断点确认路径来自 `context.*Dir`；`listFile` / `open` 在沙箱内成功。
2. **Picker 选择**。能拉起系统界面；取消时不崩溃；成功返回 URI 数组或 `photoUris`。
3. **URI 读取**。在 Picker 返回后的**下一次**用户操作（非回调内）`fileIo.open` 成功。
4. **退后台**。应用退后台再前台，临时 URI 是否仍符合预期（应失效则重新选择或走持久化）。
5. **持久化路径**（若实现）。`persistPermission` 后杀进程重启 → `activatePermission` 后再 `open`；未激活时应按官方表现为不可用。
6. **负面**。硬编码公共路径应失败或不可移植；cacheDir 文件被清理后逻辑可恢复。

**给 Agent 的提示**：

```markdown
不要声称「已在真机验证跨重启打开用户文件」除非实际执行过。请列出：

- 改动文件与选型依据
- 使用的官方文档章节（沙箱 / select-user-file / file-persistpermission 等）
- 未真机执行的项及原因
- 我建议在目标设备上执行的步骤与预期

不要编造 Linux 云端沙箱可直接验证 Picker UI 的结论；Picker 需 UIAbility 与系统应用配合。
```

---

## 验收

- [ ] 已确认 API 版本与目标设备；未使用未核对的「仅某设备」能力冒充通用
- [ ] 应用私有数据走 Context 沙箱路径 + `fileIo`；未硬编码四级前目录路径
- [ ] `filesDir` / `cacheDir` / `tempDir` 选用与官方生命周期说明一致
- [ ] 用户文档类走 `DocumentViewPicker`；图库图片/视频走 `photoAccessHelper.PhotoViewPicker`；未使用废弃 `picker.PhotoViewPicker`
- [ ] 理解 Picker URI **临时**权限；退后台失效已在设计或文档中体现
- [ ] 跨重启访问用户 URI 时，已按官方走 `persistPermission` + `activatePermission`（若适用），并处理 `FILE_ACCESS_PERSIST`
- [ ] 未在手机端默认依赖 `Environment` 公共目录扫盘（除非官方能力与支持设备均满足）
- [ ] 与 [应用权限工作流](./app-permissions-system-user-grant.md)、[持久化工作流](./data-persistence-preferences-kv-rdb.md) 无冲突表述
- [ ] 真机或模拟器验证过至少一条 Picker 选择与沙箱读写路径（未执行须说明）
- [ ] 文档与代码中没有本次未核对的 API、权限名、版本门槛或设备范围

---

## 相关资源

官方指南（以华为开发者文档为准）：

- [应用沙箱目录](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-sandbox-directory)：沙箱隔离、Context 路径、files/cache/temp/preferences/database 等说明
- [应用文件概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-overview)：应用文件与沙箱关系
- [应用文件访问 (ArkTS)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-file-access)：`fileIo` 读写与示例
- [用户文件概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/user-file-overview)：用户文件归属与授权原则
- [选择用户文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/select-user-file)：Picker 选型、临时 URI、DocumentViewPicker / PhotoViewPicker 演进说明
- [保存用户文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/save-user-file)：save 权限与图库隔离
- [授权持久化](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/file-persistpermission)：`fileShare.persistPermission` / `activatePermission` / `FILE_ACCESS_PERSIST`
- [使用 Picker 选择媒体库资源](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/photoaccesshelper-photoviewpicker)：photoAccessHelper.PhotoViewPicker 与 URI 只读、打开时机
- [获取并使用公共目录](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/request-dir-permission)：Environment 与设备/API 约束
- [用户文件 URI 介绍](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/user-file-uri-intro)：URI 使用方式（按需查阅）
- [基础文件 IO 错误码](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-filemanagement)：如 13900002
- [@ohos.file.picker](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-file-picker)：DocumentViewPicker；PhotoViewPicker 废弃说明

交叉：

- [HarmonyOS 应用权限申请](./app-permissions-system-user-grant.md)：`FILE_ACCESS_PERSIST` 与公共目录用户授权
- [应用数据持久化](./data-persistence-preferences-kv-rdb.md)：`preferencesDir` / `databaseDir` 与 Preferences、RDB 边界
- [Stage 模型模块化](./stage-modularization-hap-hsp-har.md)：HAP 级沙箱目录与卸载语义