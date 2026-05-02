# Agent CLI / 前后端协议文档调研

## 1. 目的

本文档用于为后续撰写以下文档提供调研底稿：

* `Agent CLI` 文档
* `前后端协议` 文档
* 事件 / schema / 生命周期补充文档

目标不是直接定稿协议，而是先回答三件事：

1. 我们当前文档里已经定义了什么；
2. 还缺哪些“真正的协议层”内容；
3. 类似产品通常如何组织这类协议。

---

## 2. 当前仓库文档现状

当前仓库只有 4 份产品侧文档：

* `docs/01-product/PRD.md`
* `docs/01-product/Feature-Spec.md`
* `docs/02-models/Domain-Model.md`
* `docs/01-product/Product-Interaction-State-Machine.md`

它们已经把产品语义定义得比较完整，但仍然停留在“产品/领域/交互”层，还没有形成可实现的 Agent CLI 或前后端线协议。

### 2.1 已经明确的内容

#### A. Agent 入口与职责边界

`PRD` 已经明确：

* Agent 通过 `Skill + CLI` 操作黑板；
* CLI 需要承担：
  * 创建会话；
  * 打开 HTML 页面；
  * 读取人类操作；
  * 接收 `Proceed`；
  * 提交 Agent 修改；
  * 写入版本说明；
  * 结束会话并返回总结上下文。

这意味着产品已经隐含存在一个“Agent 调用面”，只是还没写成正式命令面与返回 schema。

#### B. 顶层会话状态

当前文档已稳定定义 5 个顶层状态：

* `active`
* `proceeding`
* `reviewing`
* `history_preview`
* `closed`

并且已经明确：

* 只有 `active` 能生产新输入；
* `proceeding` 是不可交互的锁定态；
* `reviewing` 是统一审阅态；
* `flow` 和 `pr` 共享同一份 `reviewChangeSet`。

这对协议很重要，因为状态迁移将直接决定前后端事件枚举。

#### C. 核心领域对象

当前领域模型已经相对完整，核心对象包括：

* `BlackboardSession`
* `WorkingSet`
* `ReviewChangeSet`
* `Version`
* `Paragraph`
* `Bullet`
* `Change`

其中协议最关键的是这三组区分已经明确：

* `Version.content` 是历史事实；
* `WorkingSet.currentContent` 是当前现场；
* `ReviewChangeSet.candidateContent` 是候选结果。

以及：

* `Bullet` 是 Agent 输入事件；
* `Change` 是审阅输出对象。

这为协议分层提供了很好的基础。

#### D. Bullet 生命周期

当前文档已经定义：

* `Bullet.type`: `edit | comment`
* `Bullet.status`: `new | processing | ready | applied`

并且强调：

* `Bullet` 是输入事件，不是 diff；
* `Bullet` 有段落与选区锚点；
* 处理顺序按 `queueOrder`，而不是视觉位置。

这天然适合抽象成前后端事件流：

* `bullet.created`
* `bullet.processing_started`
* `bullet.ready`
* `bullet.applied`

#### E. Proceed 收敛流程

当前文档已经把一次回合收敛拆成 3 个可感知阶段：

* `resolving_bullets`
* `synthesizing_changes`
* `materializing_review`

这是非常适合协议化的，因为它们本身就是前端 loading 状态与 Agent/后台执行状态之间的桥梁。

#### F. 审阅对象与审阅结算

当前文档已经明确：

* 一次 `Proceed` 最多只有一个 `ReviewChangeSet`；
* `ReviewChangeSet` 同时拥有：
  * `candidateContent`
  * `changes`
* `Change.status`: `pending | accepted | rejected`
* 至少一个 `accepted` 时生成新 `Version`；
* 全部 `rejected` 时回退到原 `WorkingSet`。

这意味着协议已经可以稳定建模：

* review 创建事件
* 单个 change 更新事件
* 审阅结算结果事件
* 版本生成事件

### 2.2 当前文档的主要缺口

现有文档缺的不是业务语义，而是“线协议级别”的约束。

至少还缺以下内容：

#### A. Actor 边界未落图

当前文档没有把下面几层明确拆开：

* Agent 运行时
* CLI
* 黑板服务端
* HTML 前端
* 模型推理/工具执行层
* 存储层

如果不先画清边界，后续协议文档会混在一起。

#### B. 没有正式 command / event / query 分类

目前所有能力都是自然语言描述，还没有拆成：

* Agent -> Backend 的 command
* Frontend -> Backend 的 command
* Backend -> Frontend 的 event
* Agent / Frontend 的 query / snapshot read

#### C. 没有 wire schema

当前缺少正式的：

* 请求 envelope
* 响应 envelope
* 事件 envelope
* 错误 envelope
* 分页 / 游标 / 增量同步 schema

#### D. 没有时序与并发约束

例如以下问题尚未协议化：

* `Proceed` 如何防重入；
* 编辑提交与 `Proceed` 点击并发时谁先成功；
* 前端断线重连如何恢复；
* Agent 侧轮询还是订阅；
* `reviewing` 期间前端是否还能发任何非审阅命令。

#### E. 没有版本与兼容性策略

当前没有说明：

* 协议版本号放在哪里；
* 是否允许增量字段扩展；
* 老前端/老 CLI 如何兼容新服务端。

#### F. 没有错误模型

比如应区分：

* 业务拒绝：当前状态不允许该操作
* 并发冲突：版本不匹配
* 系统失败：Agent 中断 / 服务端异常
* 可恢复错误：重试即可
* 不可恢复错误：需回退或关闭会话

---

## 3. 类似产品/协议的设计方式

这一部分不要求“功能一样”，而是看这些成熟系统如何组织协议。

### 3.1 OpenAI Responses API: 语义化事件流

官方文档显示，Responses API 的 streaming 不是只吐 token，而是提供“typed semantic events”，并可通过 SSE 流式传输。文档同时把生命周期事件与内容事件拆开，例如：

* `response.created`
* `response.output_text.delta`
* `response.completed`
* 以及函数调用相关事件

对我们最有参考价值的不是具体字段，而是两个设计原则：

1. 流里传的是“有类型的事件”，不是非结构化日志。
2. 生命周期事件与内容增量事件并存。

对本项目的启发：

* `proceeding`、`reviewing`、`version created` 这类状态，不应该混在普通文本输出里；
* 前端不应靠解析文案推断状态，而应消费明确的事件类型。

来源：

* OpenAI Streaming guide: <https://developers.openai.com/api/docs/guides/streaming-responses>

### 3.2 Anthropic Claude Tool Use / Streaming: 内容块驱动 + 工具 schema

Anthropic 官方文档展示了另一种很清晰的协议组织方式：

* 工具定义通过 `tools` 顶层参数提供；
* 每个工具有：
  * `name`
  * `description`
  * `input_schema`
* 流式输出按消息块推进：
  * `message_start`
  * `content_block_start`
  * `content_block_delta`
  * `content_block_stop`
  * `message_delta`
  * `message_stop`

这说明 Anthropic 把协议拆成了两层：

1. 工具契约层：JSON Schema 描述输入；
2. 运行事件层：消息如何逐步展开。

对本项目的启发：

* `Agent CLI` 应把可调用动作定义成稳定的 command schema，而不是只写命令示例；
* 前端流式协议也应分成：
  * 整体生命周期事件；
  * 可增量展开的内容块 / 进度块。

来源：

* Claude tool use overview: <https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview>
* Claude define tools: <https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools>
* Claude streaming: <https://platform.claude.com/docs/en/build-with-claude/streaming>

### 3.3 MCP: 先分消息层，再分传输层

MCP 规范的关键做法是：

* 消息层使用 `JSON-RPC`
* 传输层独立定义
* 标准传输包括：
  * `stdio`
  * `Streamable HTTP`
* HTTP 场景中可以通过 SSE 承载持续事件
* 还明确考虑了：
  * 断线恢复
  * `Last-Event-ID`
  * 显式取消
  * 本地服务安全约束，例如 `Origin` 校验

对本项目的启发非常直接：

* `Agent CLI 协议` 和 `前后端流协议` 最好不要混成一个东西；
* 应先定义“消息语义”，再决定 transport；
* 如果前端用 SSE / WebSocket，必须补上重连、重放、取消、去重规则；
* 如果 CLI 是本地调用，可以借鉴“命令/通知/响应”三分法。

来源：

* MCP transports: <https://modelcontextprotocol.io/specification/draft/basic/transports>

### 3.4 LSP: 明确 Host/Client/Server 的职责边界

LSP 的核心价值不是字段设计，而是“先把编辑器和语言服务端之间的边界固定下来”。官方说明强调：

* 目标是标准化 development tool 与 language server 之间的通信；
* 消息格式基于 `JSON-RPC`。

对本项目的启发：

* 先定义 “Agent / CLI / 黑板服务 / Web 前端” 谁对谁说话；
* 只有边界清楚，协议文档才不会把 UI 交互规则、业务规则、传输规则混写。

来源：

* LSP overview: <https://microsoft.github.io/language-server-protocol/>

### 3.5 Jupyter Messaging: 请求/回复 与 广播副作用分离

Jupyter Messaging 协议里有几个特别值得借鉴的设计：

* 前端与 kernel 之间不是单一消息流，而是不同职责通道；
* 请求/回复与 side effects 广播分离；
* 每条消息都有独立 header；
* 有 `parent_header` 表示因果关系；
* 明确建议双方容忍未知消息类型和额外字段，以便协议演进。

对本项目的启发：

* `command ack` 与 `session event` 应区分；
* 事件最好带上：
  * `eventId`
  * `causationId`
  * `requestId`
  * `sessionId`
  * `sequence`
* 未来协议升级时应允许前端忽略不认识的附加字段。

来源：

* Jupyter messaging spec: <https://jupyter-client.readthedocs.io/en/stable/messaging.html>

---

## 4. 对我们最有价值的通用结论

综合上面的官方资料，可以归纳出 7 条几乎可以直接拿来用的协议设计原则。

### 4.1 先分层，再写字段

建议至少分 3 层：

1. 领域层
   `BlackboardSession` / `WorkingSet` / `ReviewChangeSet` / `Version` / `Bullet` / `Change`
2. 命令层
   create / edit / comment / proceed / accept / reject / restore / close
3. 事件层
   created / updated / processing / resolved / failed / closed

否则会把“一个对象是什么”和“怎么通知它变化了”写混。

### 4.2 协议必须事件化，而不是文案化

前端绝不应通过解析：

* “正在统合修改方案”
* “Agent 已处理完毕”

来推断状态。

应该直接消费类似：

* `proceed.started`
* `proceed.stage_changed`
* `review_change_set.created`
* `review.change_updated`
* `version.created`

### 4.3 Command 与 Event 要分开

推荐统一成下面的心智模型：

* Command: 某一方请求系统做一件事
* Event: 系统广播一件已发生的事实
* Query: 某一方读取当前快照

例如：

* `session.proceed` 是 command
* `proceed.started` 是 event
* `session.get_snapshot` 是 query

### 4.4 Transport 与 Payload 要分开

文档里应明确：

* CLI 到服务端可以是本地命令调用、stdio RPC、HTTP RPC；
* 服务端到前端可以是 SSE 或 WebSocket；
* 但消息 schema 尽量共用。

这样后续换 transport 时，不必重写业务协议。

### 4.5 所有长流程都要有 correlation

尤其是 `Proceed` 这种跨多阶段长流程，建议所有相关事件都带：

* `requestId`
* `sessionId`
* `eventId`
* `sequence`
* `causationId`
* `emittedAt`

否则断线重连、前端补事件、Agent 日志排障都会很痛苦。

### 4.6 协议必须先写失败语义

比起“成功时返回什么”，更重要的是明确：

* 哪些错误会回滚；
* 哪些错误只会停在当前状态；
* 哪些错误可重试；
* 哪些错误要求前端提示用户刷新或重连。

这点在 `Proceed` 上尤其重要，因为你们当前产品已经定义了失败后要回到 `Proceed` 前状态。

### 4.7 兼容性要内建

建议协议默认允许：

* 忽略未知字段；
* 忽略未知但可选事件类型；
* 用 `protocolVersion` 声明 breaking 版本；
* 用 capability / feature flags 声明可选能力。

---

## 5. 适合本项目的协议文档组织方式

结合当前产品定义，最适合的不是一篇大杂烩，而是 3 份文档。

### 5.1 文档 A: Agent CLI 文档

建议聚焦 Agent 如何调黑板能力，不写前端细节。

建议包含：

* 设计目标
* Actor 边界
* CLI 命令总览
* 每个命令的：
  * 输入参数
  * 返回结果
  * 触发副作用
  * 幂等性
  * 失败码
* 会话生命周期
* runtime 如何将会话事件桥接进当前 Agent 长会话

建议命令集合至少覆盖：

* `blackboard.create_session`
* `blackboard.get_snapshot`
* `blackboard.mark_bullet_ready`
* `blackboard.submit_review_candidate`
* `blackboard.close_session`

注：

这里的命令名只是建议，最终命名可以再收敛。

当前讨论后进一步收敛出的 V1 结论：

* `main agent` 负责总任务编排，实际调用黑板 CLI 的是专用 `subagent`；
* `subagent` 自己调用 `create_session`，而不是 `main agent create + subagent attach`；
* 黑板运行时整体采用 `command + event stream`；
* 但 `subagent-facing CLI` 不暴露显式 `await_event`，事件由 runtime 桥接进当前 Agent 长会话；
* `BulletResolution` 是 `subagent-local working object`，不作为 backend 持久化会话对象保存；
* backend 只感知 bullet 生命周期状态，例如 `new -> processing -> ready -> applied`；
* `submit_review_candidate` 在 V1 只提交整篇 `candidateContent`。

### 5.2 文档 B: 前后端协议文档

建议聚焦 Browser 前端与服务端之间如何同步会话状态。

建议按以下结构：

* Transport 选择
  * 首选 SSE 还是 WebSocket
  * 为什么
* Snapshot schema
* Command schema
* Event schema
* 重连 / 重放 / 去重
* 并发与状态守卫
* 错误处理

前端 command 至少应覆盖：

* `paragraph.edit.commit`
* `paragraph.edit.cancel`
* `bullet.comment.create`
* `bullet.update`
* `session.proceed`
* `review.change.accept`
* `review.change.reject`
* `review.accept_all_remaining`
* `review.reject_all_remaining`
* `history.restore_version`
* `session.close`

服务端 event 至少应覆盖：

* `session.created`
* `session.snapshot`
* `paragraph.updated`
* `bullet.created`
* `bullet.status_changed`
* `working_set.rebased`
* `proceed.started`
* `proceed.progress_updated`
* `proceed.stage_changed`
* `review_change_set.created`
* `review.change_status_changed`
* `review.resolved`
* `version.created`
* `session.closed`
* `error.raised`

### 5.3 文档 C: 对象与事件 Schema 附录

把所有核心 schema 单独沉淀成附录或 JSON Schema 文件：

* `BlackboardSession`
* `WorkingSet`
* `Paragraph`
* `Bullet`
* `ReviewChangeSet`
* `Change`
* `Version`
* `CommandEnvelope`
* `EventEnvelope`
* `ErrorEnvelope`

如果后面要做 SDK、mock server、前端联调，这部分会非常值钱。

---

## 6. 建议优先补齐的协议字段

下面这些字段建议在第一版协议里统一存在。

### 6.1 通用 envelope

建议所有 command / response / event 统一带：

* `protocolVersion`
* `sessionId`
* `requestId`
* `eventId`
* `causationId`
* `sequence`
* `timestamp`

根据类型再补：

* `command`
* `eventType`
* `payload`
* `error`

### 6.2 并发控制

建议至少补：

* `workingSetRevision`
* `reviewChangeSetId`
* `baseVersionId`

用于判断：

* 当前提交是否基于过期快照；
* 当前审阅动作是否仍作用于最新 review 对象；
* 历史恢复是否覆盖了别的前端已提交的新现场。

### 6.3 Error 模型

建议至少区分：

* `INVALID_STATE`
* `REVISION_MISMATCH`
* `NOT_FOUND`
* `PROCEED_IN_PROGRESS`
* `REVIEW_NOT_OPEN`
* `SESSION_CLOSED`
* `INTERNAL_ERROR`
* `AGENT_ABORTED`

并明确每类错误的：

* 是否可重试
* 是否需要刷新快照
* 是否会引起状态回退

---

## 7. 推荐的撰写顺序

建议不要一上来写“接口列表”，而是按下面顺序产出。

### 第一步：补一张系统边界图

先画出：

* Agent
* CLI
* Blackboard Backend
* Frontend
* Model/Worker
* Storage

并标清谁发 command，谁收 event。

### 第二步：先写状态驱动的事件表

把当前文档里的状态迁移翻成事件表：

* 谁触发
* 前置条件
* 成功事件
* 失败事件
* 是否回滚

### 第三步：再写命令契约

等事件表稳定后，再定义：

* 命令名
* 请求 payload
* 成功响应
* 异步副作用事件
* 错误码

### 第四步：最后定 transport

只有在消息语义稳定后，才决定：

* CLI 是纯命令式还是 RPC 化；
* Frontend 是 SSE 还是 WebSocket；
* 是否需要 resume token / last event id。

---

## 8. 结论

当前仓库最强的部分是：

* 产品状态机已经很完整；
* 领域对象边界已经比较清楚；
* `Bullet -> Proceed -> ReviewChangeSet -> Version` 这条主链路已经能支撑协议设计。

当前最缺的部分是：

* Actor 边界图；
* command / event / query 三分法；
* request / response / event envelope；
* 并发控制；
* 重连恢复；
* 错误模型；
* 协议版本与兼容性策略。

从外部成熟范式看，最值得借鉴的是：

* OpenAI / Anthropic 的“typed event stream”
* MCP / LSP 的“先分消息层与边界，再定 transport”
* Jupyter 的“请求回复与广播副作用分离 + 因果关联字段”

如果后续要正式开写文档，建议下一步直接补两份东西：

1. `系统边界与消息分层图`
2. `事件枚举与 command 枚举草案`

这两份一旦稳定，`Agent CLI` 文档和 `前后端协议` 文档就能自然写出来。

---

## 9. 参考资料

### 仓库内文档

* `docs/01-product/PRD.md`
* `docs/01-product/Feature-Spec.md`
* `docs/02-models/Domain-Model.md`
* `docs/01-product/Product-Interaction-State-Machine.md`

### 外部官方资料

* OpenAI Streaming Responses
  <https://developers.openai.com/api/docs/guides/streaming-responses>
* Anthropic Tool Use Overview
  <https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview>
* Anthropic Define Tools
  <https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools>
* Anthropic Streaming
  <https://platform.claude.com/docs/en/build-with-claude/streaming>
* Model Context Protocol Transports
  <https://modelcontextprotocol.io/specification/draft/basic/transports>
* Language Server Protocol
  <https://microsoft.github.io/language-server-protocol/>
* Jupyter Messaging Specification
  <https://jupyter-client.readthedocs.io/en/stable/messaging.html>
