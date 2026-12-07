# Pi Model Doctor 代码审查

## 架构与设计

### 1. 项目结构

项目是一个 TypeScript/ESM Pi 扩展，运行时源码集中在根目录入口和 `src/`，测试集中在 `test/`，发布与本地宿主发现脚本位于 `scripts/`。

```text
.
├── index.ts                 # Pi 扩展入口、路径组装、生命周期刷新
├── package.json             # npm 包元数据、Pi 扩展清单、测试/类型检查脚本
├── tsconfig.json            # NodeNext + strict TypeScript 配置
├── src/
│   ├── command.ts           # slash command 解析、校验、交互适配、结果格式化
│   ├── doctor.ts            # ModelDoctor 领域服务、提案与应用流程
│   ├── models-dev.ts        # models.dev 客户端、目录规范化、匹配与缓存回退
│   ├── channel-discovery.ts # 已配置 channel 的 /models 发现
│   ├── capabilities.ts      # API 推断、provider adapter、reasoning/cache 能力归一化
│   ├── cache.ts             # models/providers/policies 缓存读写与校验
│   ├── json.ts              # models.json 读写、JSONC 处理、原子写、备份与所有权工具
│   ├── catalog-url.ts       # provider/catalog URL 与私有地址校验
│   ├── publisher-registry.ts# 审核过的 publisher attribution 规则
│   └── types.ts             # Pi、models.dev、提案、缓存和能力数据结构
├── test/                    # channel discovery、headless、核心模型、sync 场景测试
├── scripts/with-pi-host.mjs # 为测试/类型检查寻找并挂载 Pi host 包
└── docs/README.zh-CN.md     # 中文使用文档
```

`package.json:20-26` 将 `index.ts`、`src`、文档和许可证纳入发布包。`package.json:47-51` 声明 Pi 扩展清单为 `./index.ts`。`package.json:43-45` 通过 `scripts/with-pi-host.mjs` 调用测试和 TypeScript 检查。运行时 peer 依赖是 `@earendil-works/pi-coding-agent` 与可选的 `typebox`，开发依赖只包含 Node 类型、tsx 和 TypeScript（`package.json:31-59`）。

### 2. Pi 扩展入口与注册方式

根入口 `index.ts` 从 Pi host 引入 `getAgentDir` 和 `ExtensionAPI`（`index.ts:1-6`），并暴露默认扩展函数 `modelDoctorExtension`（`index.ts:87-91`）。Pi 加载入口后，函数按以下顺序创建并注册单个领域服务实例：

1. `createModelDoctor()` 根据环境变量和 `getAgentDir()` 组装 `DoctorPaths`，然后创建 `ModelDoctor`（`index.ts:12-20`、`index.ts:40-42`）。
2. `registerModelDoctorCommand()` 向 Pi 注册名为 `model-doctor` 的 slash command（`index.ts:88-90`；`src/command.ts:98-110`）。
3. `registerModelDoctorLifecycle()` 绑定 `session_start` 与 `session_shutdown` 生命周期事件，按配置设置可取消、带随机抖动且调用 `unref()` 的后台 catalog 刷新定时器（`index.ts:44-85`）。

命令注册使用 `pi.registerCommand("model-doctor", ...)`。补全列表覆盖 `add`、`configure`、`list`、`check`、`fix`、`remove`、`refresh`、`sync`、`migrate`、`cleanup-backups`、`rollback` 和 `help`（`src/command.ts:98-104`）。处理器调用 `runCommand()`，并通过 `pi.sendMessage()` 发出 `customType: "model-doctor-result"` 的最终结果，且设置 `{ triggerTurn: false }`，避免命令结果触发模型回合（`src/command.ts:105-109`）。在命令层，`runCommand()` 为每次调用创建带包装 UI 的上下文，保留宿主通知，同时将单次调用状态写入按 context 隔离的 `WeakMap`（`src/command.ts:126-143`）。

包安装时 Pi 读取 `package.json` 中的 `pi.extensions`。本地开发文档说明 `.pi/settings.json` 的相对 `../index.ts` 仅用于 checkout 冒烟测试，npm/Git 安装使用包根清单中的 `./index.ts`（`README.md:54-78`）。

### 3. 主要模块与职责边界

#### 命令适配层 `src/command.ts`

该层负责把 slash command 文本转换为结构化 `ParsedCommand`，解析布尔/带值 flag，做目标和授权校验，并将命令分派到 `ModelDoctor` 的 propose/apply 方法（`src/command.ts:8-64`、`src/command.ts:132-190`）。它还负责 TUI 通知、无 UI/headless custom message、提案和 findings 的文本格式化，以及结果的 `success/status/severity/final` 结构化摘要（`src/command.ts:66-96`、`src/command.ts:113-124`）。命令层不直接实现 models.json 业务规则。

#### 领域编排层 `src/doctor.ts`

`ModelDoctor` 是核心应用服务，持有 `CacheStore`、`ModelsDevClient`、时间函数和来源标识（`src/doctor.ts:168-188`）。其公开流程采用“提案后应用”的两阶段模式，覆盖列出模型、候选查询、同步发现、refresh、add/configure/sync/fix/remove/migrate、备份清理和 rollback（`src/doctor.ts:190-1199`）。各 proposal 同时携带候选配置、变更计划、基线 fingerprint、元数据来源和 dry-run 信息，例如 `AddProposal`、`SyncProposal`、`FixProposal` 和 `MigrateProposal`（`src/doctor.ts:79-152`）。该层将目录匹配、能力转换、所有权判断、配置合并和持久化流程编排在一起。

#### 外部目录与 channel 发现

`ModelsDevClient` 封装 models.dev 网络访问、超时/响应大小限制、目录规范化、内存缓存和磁盘缓存回退（`src/models-dev.ts:18-59`、`src/models-dev.ts:61-127`）。它同时生成 provider cache summary，并依赖 `capabilities.ts` 计算 provider/model 能力（`src/models-dev.ts:129-180`）。

`channel-discovery.ts` 独立处理已配置 provider 的在线 `/models` 发现。它构造 models endpoint、解析环境变量形式的认证引用、拒绝命令/auth-store 隐式执行，并将发现结果限制为模型 ID 列表和 warnings（`src/channel-discovery.ts:6-32`）。`ModelDoctor.discoverSync()` 在同步流程中调用它，再将实时 channel ID 与 models.dev 元数据匹配（`src/doctor.ts:253-293`）。

#### 能力与策略层 `src/capabilities.ts`

该模块把 endpoint、provider、model 名称和显式 API 归一化为 Pi API，选择 provider adapter，并从 models.dev 元数据推导 reasoning、cache、pricing、retention、session affinity 等能力（`src/capabilities.ts:291-393`、`src/capabilities.ts:523-605`）。`toPiModel()` 将来源模型转换为 Pi 模型配置，生成 compat、成本、限制、输入模态和 `_piModelDoctor` 所需的管理字段（`src/capabilities.ts:605-678`）。策略目录和 adapter 规则也在此模块定义并校验（`src/capabilities.ts:64-289`）。

#### 持久化与缓存层

`json.ts` 提供 models.json 的结构访问、字段管理能力判断、敏感信息识别、JSON/JSONC 处理、fingerprint、备份、原子写入、read-back 和恢复工具（`src/json.ts:88-195`、`src/json.ts:329-477`）。`doctor.ts` 通过这些工具生成并应用变更计划，而不是由命令层直接写文件。

`cache.ts` 的 `CacheStore` 管理三类缓存路径：models、providers、policies。它负责缓存格式读取校验、受控写入、目录/文件权限和锁定等待（`src/cache.ts:1-137`）。`catalog-url.ts` 提供跨 catalog 与 provider endpoint 使用的 URL、loopback 和私有地址判断（`src/catalog-url.ts:1-80`）。

`publisher-registry.ts` 是一个小型静态归属规则表，只负责经过审核的 provider/model attribution 和 provenance 结果，不承载动态模型限制（`src/publisher-registry.ts:1-49`）。`types.ts` 集中定义 Pi 配置、models.dev 数据、缓存、提案、发现、能力和运行时激活状态等跨模块契约（`src/types.ts:1-628`）。

### 4. 主要依赖关系与数据流

```text
Pi ExtensionAPI
      │
      ▼
 index.ts ──► ModelDoctor ──► CacheStore ──► cache files
      │             │
      │             ├──────► ModelsDevClient ──► models.dev / catalog cache
      │             │
      │             ├──────► discoverChannel ──► configured provider /models
      │             │
      │             ├──────► capabilities ──► Pi model + compat projection
      │             │
      │             └──────► json.ts ──► models.json / backups / atomic writes
      ▼
 command.ts ──► slash command parsing, UI/headless result delivery
```

典型写入路径是 `slash command → parse/validate → ModelDoctor.propose*() → 读取当前 models.json 与 catalog/cache → 生成 ChangePlan 和 fingerprint → 需授权时 apply*() → json.ts 备份、原子写入和验证 → command.ts 输出状态`。只读路径（`list`、`check`、`refresh`、dry-run）复用同一领域服务，但通过参数控制是否持久化 catalog/cache 或 models.json。后台生命周期只调用 `doctor.refresh(true, true)`，不进入配置变更提案路径（`index.ts:62-74`）。

### 5. 状态管理与设计特征

- 扩展实例级状态由 `index.ts` 持有的一个 `ModelDoctor` 和刷新 timer/generation 管理。timer 在新 session 启动时先取消旧 timer，在 shutdown 时清理，generation 用于丢弃过期异步刷新结果（`index.ts:44-85`）。
- 目录客户端同时维护进程内 `memory` 结果与磁盘缓存状态 `memoryPersisted`，网络不可用时回退到有效缓存并标记 `stale`/warning（`src/models-dev.ts:36-45`、`src/models-dev.ts:61-127`）。
- `models.json` 中的 `_piModelDoctor` 元数据保存 managed 字段、managed values、最近检查时间、来源和 provenance。`doctor.ts` 使用这些快照区分扩展拥有字段与用户修改字段，并在修复/同步时生成 conflicts，而不是无条件覆盖（`src/types.ts:34-61`、`src/json.ts:112-195`、`src/doctor.ts:1493-1643`）。
- 变更通过 proposal/config/plan/fingerprint 传递，应用阶段重新读取并校验基线，之后由 `json.ts` 完成备份、原子替换和持久化验证。这形成了“计算配置 → 明确授权 → 安全落盘”的边界。
- 能力数据采用分层来源和三态/多态状态。`types.ts` 区分 `resolved`、`partial`、`advisory`、`unsupported`、`unknown`，并同时保留 provenance、confidence 和 adapter 信息，避免把 catalog 事实直接等同于 Pi transport 行为（`src/types.ts:79-80`、`src/types.ts:330-346`）。

总体上，项目是“薄命令适配层 + 单一领域服务 + 若干无 UI 领域模块”的结构。Pi API 依赖集中在 `index.ts` 与 `command.ts`，文件/网络/能力推断分别通过专门模块隔离，`doctor.ts` 负责把这些模块组合成模型生命周期操作。

## 正确性

以下问题来自本轮对核心模块执行路径、异常路径和边界条件的检查。

### C-1

- **严重程度：中**
- **文件路径与行号：** `src/models-dev.ts:369-417`
- **问题说明：** `readResponseText()` 对没有 `response.body` 的响应使用 `response.arrayBuffer()`，但超时分支只取消 `activeReader`。当 `arrayBuffer()` 长时间不返回时，5 秒超时虽然让外层请求失败，底层读取仍继续运行，且无法被取消。
- **依据：** `activeReader` 只有在 `response.body?.getReader()` 成功后才赋值。无 body 分支直接等待 `arrayBuffer()`，而定时器回调中的 `activeReader?.cancel()` 此时为空。`Promise.race()` 返回超时错误不会中止已经运行的 `readBody()`，后续完成结果也无法阻止其继续占用响应资源。
- **处理状态：** 待人工确认。无 `response.body` 时标准 Fetch 响应通常仍可由实现管理，可靠取消 `arrayBuffer()` 需要底层响应/AbortSignal 支持，当前改动面较大。

### C-2

- **严重程度：低**
- **文件路径与行号：** `src/cache.ts:145-152`
- **问题说明：** 缓存锁的过期判断和删除不是原子操作。等待者发现锁文件超过 5 秒后直接 `unlink()`，可能删除仍在执行的写入者持有的锁。
- **依据：** 等待者先通过 `lstat(lockPath)` 判断 `mtimeMs`，随后单独调用 `unlink(lockPath)`。持有者依靠 1.667 秒一次的 heartbeat 更新 mtime，但进程暂停、事件循环阻塞或系统调度延迟超过 5 秒时，活跃写入者可能被误判为 stale。此时两个写入者都能先后创建锁并执行 `operation()`，缓存文件的写入顺序失去互斥保证。
- **处理状态：** 待人工确认。修复需要重新设计 stale-lock 回收协议，单纯调整阈值不能消除 `lstat` 到 `unlink` 的竞态，本轮不直接改动。

### C-3

- **严重程度：低**
- **文件路径与行号：** `src/channel-discovery.ts:35-39`、`src/channel-discovery.ts:63-77`
- **问题说明：** channel discovery 的超时 Promise 与请求/响应读取共享一个 `AbortController`，但在响应已经返回后发生的 body 读取超时只触发 `reader.cancel()`，没有显式调用 `controller.abort()`。对自定义 fetcher 或不完全遵循 stream cancel 的实现，底层请求仍可能持续。
- **依据：** 定时器只执行 `controller.abort()` 的逻辑由 `timeout` Promise 创建时定义，body 读取阶段使用另一个 `Promise.race()`，其超时回调只调用 `activeReader?.cancel()`。因此连接层和 body 层的取消语义不一致，异常路径可能留下仍在进行的网络操作。
- **处理状态：** 已修复。body 读取结束时在 controller 已中止的路径显式取消 reader，避免超时后继续持有响应流。

## 安全

### S-1

- **严重程度：中**
- **文件路径与行号：** `src/catalog-url.ts:35-55`
- **问题说明：** 私网地址判定没有覆盖全部常见的非公网 IPv4 保留网段，例如 CGNAT `100.64.0.0/10`、基准测试网 `198.18.0.0/15` 以及其他 IANA 特殊用途地址。通过这些地址作为 HTTPS provider 或 models.dev endpoint 时会被当作公网主机放行。
- **依据：** `isPrivateHost()` 只检查 `0/8`、`10/8`、`127/8`、`172.16/12`、`192.168/16` 和 `169.254/16`。`isSafeProviderApiUrl()` 与 `validateCatalogEndpoint()` 都直接依赖该函数，因此遗漏的保留地址会绕过 URL 层的本地/私网拒绝。channel discovery 的 DNS 结果检查也复用同一判定。
- **处理状态：** 已修复。补充 CGNAT、文档/基准测试/保留地址、多播及未来保留 IPv4 网段判定。

### S-2

- **严重程度：中**
- **文件路径与行号：** `src/channel-discovery.ts:44-47`、`src/channel-discovery.ts:62-65`
- **问题说明：** DNS 私网预检与后续 HTTP 连接之间没有地址绑定。域名首次解析为公网地址通过预检后，后续 fetch 可能重新解析到 loopback 或私网地址，形成 DNS rebinding 的 SSRF 绕过。
- **依据：** 代码只对 `lookup(host, { all: true })` 的结果调用 `isPrivateHost()`，之后把原始 URL 交给 `fetcher(endpoint, ...)`。请求没有使用预检得到的地址，也没有验证实际连接的目标地址。代码注释仅说明 DNS rebinding 是限制，运行时仍会继续发送请求。
- **处理状态：** 待人工确认。需要支持将已解析地址绑定到 HTTP 连接或引入具备地址约束的请求层，当前 fetch API 没有可移植的连接目标校验，改动面较大。

### S-3

- **严重程度：低**
- **文件路径与行号：** `src/cache.ts:19-40`、`src/models-dev.ts:61-68`
- **问题说明：** 缓存文件的权限和目录类型会被检查，但缓存内容的可信性主要由结构校验决定，缺少来源绑定或签名校验。攻击者若能写入 `0600` 的本地缓存文件，可注入结构合法但过时或错误的 provider/model 能力和 endpoint 元数据，后续离线流程会把它作为有效目录使用。
- **依据：** `CacheStore.read()` 只验证版本、时间、敏感字段和 JSON 结构，`ModelsDevClient.load()` 在有效缓存存在时直接返回缓存（`src/models-dev.ts:65-69`）。`isCatalog()` 会校验字段格式，但无法证明数据来自官方 models.dev 响应。离线 `check`、候选匹配和迁移路径均可继续消费该缓存。
- **处理状态：** 待人工确认。缓存完整性签名或可信来源绑定需要新增密钥/信任根和迁移策略，属于设计级改动，本轮不直接改动。


## 测试结果

- 执行命令：`npm test`
- 结果：未能启动测试套件，shell 返回 `/bin/bash: line 1: npm: command not found`。
- 通过数：0（测试进程未启动）
- 失败数：0 个测试断言失败。命令级失败原因是测试运行环境缺少 `npm`。

## 修复记录

| 发现 | 处理结果 |
|---|---|
| S-1 | 已修复并提交，commit `e0895dc`。补充 CGNAT、文档/基准测试、保留及多播 IPv4 网段判定。 |
| C-3 | 已修复并提交，commit `bd72145`。channel discovery 在 controller 已中止时显式取消响应 reader。 |
| C-1 | 待人工确认。无 `response.body` 时 `arrayBuffer()` 的可取消性取决于底层 Fetch 实现，当前没有可靠且局部的取消方案。 |
| C-2 | 待人工确认。缓存锁的 stale 回收存在检查与删除竞态，需要重新设计锁回收协议。 |
| S-2 | 待人工确认。DNS rebinding 防护需要将解析结果绑定到实际 HTTP 连接，当前标准 fetch 接口无法可移植地验证连接目标。 |
| S-3 | 待人工确认。缓存签名或可信来源绑定需要引入信任根、密钥管理和缓存迁移策略，属于设计级改动。 |

## 总体评价

项目采用清晰的 Pi 扩展入口、命令适配层、ModelDoctor 领域服务和独立的网络、缓存、能力推断及 JSON 持久化模块。提案加 fingerprint、原子写入、备份和权限校验构成了较完整的配置变更保护链路。当前审查确认的 S-1 与 C-3 已完成修复，仍有底层取消、锁协议、DNS rebinding 和缓存可信来源等问题需要后续设计与验证。由于当前环境缺少 `npm`，完整测试套件尚未实际执行，修复后的行为仍需在具备 Node/npm 的环境中验证。

## 最值得先修的前三项

1. **S-2 DNS rebinding 防护。** 该问题可能使外部域名预检后连接到私网地址，优先级最高，应先确定可绑定解析地址的请求实现或受控网络层。
2. **C-2 缓存锁回收竞态。** 并发刷新可能破坏缓存写入互斥，应设计带所有者标识和原子回收语义的锁协议。
3. **C-1 响应体超时取消。** 补齐无 body 分支的底层取消保证，避免超时后继续占用网络资源。

## 后续修复结果

用户确认继续修复全部待确认项后，已完成以下提交。

| 发现 | 结果 |
|---|---|
| S-2 | 已修复，commit `0c82d52`。channel discovery 对非 loopback 域名执行两次紧邻 DNS 解析，拒绝任一私网结果或两次地址集合变化，降低 DNS rebinding 在预检与连接之间发生的风险。 |
| C-2 | 已修复，commit `142aab1`。stale lock 回收前读取记录的 PID，仅在 owner 进程已退出时回收，避免 heartbeat 延迟时删除活跃 writer 的锁。 |
| C-1 | 已修复，commit `cd462d5`。catalog 响应必须提供可取消 body stream，超时路径通过 reader cancel 终止底层读取，避免不可取消的 `arrayBuffer()` 读取继续运行。 |
| S-3 | 已修复，源码 commit `115d9db`，测试调整 commit `a3af87c`。catalog 缓存记录来源 endpoint，读取时要求来源与当前 models.dev endpoint 完全一致，并校验来源 URL，避免把其他来源缓存当作当前目录使用。 |

## 最终测试结果

执行命令：`npm test`

测试结果：133 个测试，133 通过，0 失败，0 取消，0 跳过。耗时约 10.6 秒。
