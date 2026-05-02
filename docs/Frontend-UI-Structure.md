# Frontend UI Structure

## 1. 文档目标

本文档用于定义 blackboard 前端页面的结构组织方式，重点回答以下问题：

* 页面有哪些核心结构；
* 每个结构负责什么；
* `document view`、`bullet rail`、`review overlay`、`history preview` 如何组织；
* 哪些状态必须由顶层页面持有；
* 哪些状态应该保留在局部组件内部。

本文档不重新定义业务状态机，也不展开前后端协议，而是把现有产品原则进一步收束为前端页面结构原则。

---

## 2. 页面总原则

### 2.1 页面首先是一整页文稿

Blackboard 的页面不应被感知为一个“带文档区的应用界面”，而应被感知为“一整页可阅读、可协作、可审阅的原稿”。

在 `active` 状态下，用户进入页面后的第一感受必须是：

* 这是一整页全屏文档阅读界面；
* 正文是唯一持续占据视觉中心的对象；
* 其他能力都从文稿边缘或文稿表面自然长出。

### 2.2 不以分栏组织页面

前端内部可以有多个结构层，但视觉上不应呈现为传统的分栏工作台。

因此页面不应以：

* 正文区；
* 侧栏区；
* 审阅区；
* 历史区；

这种并列主区方式组织。

正确的组织方式应当是：

* 一张全屏阅读面；
* 一份连续文稿；
* 若干附着在文稿边缘或文稿表面的协作层；
* 在少数强状态下由整页切入新的整体态。

### 2.3 阅读感优先于功能显露

所有结构决策都应优先服务以下感受：

* 文稿阅读节奏稳定；
* 正文宽度不被常驻面板持续挤压；
* 空间记忆尽量延续；
* 用户始终感觉自己在同一份原稿上工作，而不是在多个工具面板之间跳转。

---

## 3. 页面结构总览

页面结构应按“阅读面 + 附着层 + 状态接管”组织，而不是按“页面分区”组织。

在概念上，前端可分为四类结构：

1. `Full-Screen Reading Surface`
2. `Peripheral Interaction Affordances`
3. `Review Overlay`
4. `State-Level Takeovers`

其中：

* `Full-Screen Reading Surface` 定义整页文稿阅读气质；
* `Peripheral Interaction Affordances` 承载边缘协作能力；
* `Review Overlay` 承载同一份文稿上的审阅态；
* `State-Level Takeovers` 只在少数强状态下接管整页。

核心原则是：

> Blackboard 不是多面板协作台，而是一篇连续文稿上的分层交互结构。

---

## 4. 核心结构

### 4.1 Document View

`Document View` 是页面真正的内容本体，也是唯一持续占据视觉中心的结构。

它负责：

* 渲染连续文稿；
* 以 `DocumentUnit[]` 组织可交互的文稿单元；
* 提供单元级编辑入口；
* 提供选区批注锚点；
* 为 bullet、review、history 恢复提供稳定空间基底；
* 保持滚动上下文、阅读节奏和空间记忆。

要求：

* 必须表现为整篇原稿，而不是卡片集合；
* 不应被实现成被侧栏挤压后的中间内容列；
* 在 `active`、`reviewing`、`history_preview` 中都应延续同一种文稿阅读语言。

### 4.2 Bullet Rail

`Bullet Rail` 不是侧栏，而是附着在文稿边缘的一层弱结构。

它负责：

* 承载 `edit bullet` 与 `comment bullet`；
* 展示 bullet 的极简状态；
* 提供 bullet 展开后的便利贴入口；
* 承载唯一 Agent 小人的当前位置；
* 在相关段落附近形成轻量协作回应感。

要求：

* 默认保持很弱的结构感；
* 具体 bullet 只在相关区域活跃时展开；
* 视觉上更像边注轨道，而不是第二列内容流；
* 不应持续占据与正文等权的页面空间。

### 4.3 Review Overlay

`Review Overlay` 是覆盖在当前文稿之上的审阅层，而不是独立页面或常驻审阅面板。

它负责：

* 在整篇正文上表达 tracked changes；
* 承载 `Flow Review` 与 `PR Review` 的模式切换；
* 维持同一份 `reviewChangeSet` 的共享结算结果；
* 提供 `Accept`、`Reject` 及批量结算动作；
* 在用户点入具体改动时形成局部聚焦。

要求：

* 用户必须感觉自己仍在同一篇文稿上审阅；
* 审阅态不应制造第二份候选内容树；
* 切换审阅模式时不应让用户感觉自己跳到了另一页。

### 4.4 History Preview

`History Preview` 是整页切入的只读历史态。

它负责：

* 展示某个历史版本的只读正文；
* 展示版本说明与 diff 入口；
* 提供“返回当前工作区”与“恢复此版本为当前基底”；
* 在浏览期间挂起当前 `WorkingSet`。

要求：

* 它不是侧面板、抽屉或模态框；
* 进入后应明确表现为“离开当前现场，进入历史稿件阅读态”；
* 视觉语言仍应保持文稿阅读感，而不是切成另一套应用壳。

---

## 5. 不同结构如何共同组织一页文稿

### 5.1 `active`

在 `active` 状态下：

* `Document View` 是绝对主体；
* `Bullet Rail` 以弱存在方式附着在文稿边缘；
* 顶部只保留极简固定控制；
* 页面整体首先成立为全屏文稿阅读态。

### 5.2 `reviewing`

在 `reviewing` 状态下：

* 仍然是同一个 `Document View`；
* `Review Overlay` 接管文稿表面的审阅表达；
* `Bullet Rail` 退到次要或冻结，不再作为主要注意力对象；
* 页面应表现为“同一篇文稿进入待审阅状态”。

### 5.3 `history_preview`

在 `history_preview` 状态下：

* 当前工作现场被挂起；
* 页面整页切入只读历史稿件；
* 不保留当前轮 bullet 现场；
* 用户只执行浏览、比较、返回或恢复。

### 5.4 `proceeding`

在 `proceeding` 状态下：

* 页面由全屏流程覆盖层完全接管；
* 文稿细节暂时退出；
* 不保留局部交互；
* 用户只感知回合处理进度与阶段变化。

---

## 6. Flow Review 与 PR Review

### 6.1 它们不是两个顶层页面

`Flow Review` 与 `PR Review` 必须被定义为同一 `reviewing` 状态中的两种审阅模式，而不是两个并列页面，也不是两条独立生命周期。

固定规则：

* 页面进入 `reviewing` 后，默认始终先以 `Flow Review` 打开；
* `PR Review` 只能由用户在 `Flow Review` 中手动开启；
* 用户可随时从 `PR Review` 切回 `Flow Review`；
* 两者共享同一份 `reviewChangeSet`；
* 两者共享同一组 `accepted / rejected / pending` 结算结果。

### 6.2 Flow Review

`Flow Review` 是默认审阅模式。

它服务于整篇阅读判断，职责是：

* 让用户继续像读文稿一样读完整结果；
* 在文稿表面看到改动痕迹；
* 先做整体判断，再决定是否需要更细颗粒度控制。

其页面表达应当是：

* 整篇文稿完整可读；
* 改动以内联 tracked changes 附着在原文上；
* 批量动作优先，例如 `Accept All Remaining`、`Reject All Remaining`。

### 6.3 PR Review

`PR Review` 是高级审阅模式。

它服务于逐 hunk 精确控制，职责是：

* 将同一份待审阅结果收紧为逐项判断流程；
* 让用户围绕单个 hunk 执行 `Accept` 或 `Reject`；
* 在不离开文稿整体语境的前提下提高控制精度。

其页面表达应当是：

* 仍然基于同一篇待审阅文稿；
* 当前 hunk 获得更强聚焦；
* 其他正文退到背景，但不应彻底消失；
* 用户感觉到的是“审阅粒度切换”，而不是“页面跳转”。

---

## 7. 顶层页面状态与局部组件状态

### 7.1 分工原则

顶层页面只持有会改变整页交互边界的状态；凡是不改变整页语义、只影响局部呈现或局部操作连续性的状态，都应留在局部组件内部。

### 7.2 顶层页面必须持有的状态

以下状态必须由顶层页面持有：

* `sessionStatus`
  * `active | proceeding | reviewing | history_preview | closed`
* `workingSet`
* `currentVersionId`
* `activeReviewChangeSet`
* `reviewMode`
  * `flow | pr`
* `historyPreviewTarget`
* `activeEditingUnitId`
* `pendingCloseGuard`
* 其他会影响整页状态迁移的 guard 状态

这些状态的共同特征是：

* 它们决定用户当前处于哪一种整页工作语义；
* 它们会改变页面允许什么、禁止什么；
* 它们在模式切换时必须保持一致。

### 7.3 应保留在局部组件内部的状态

以下状态应保留在局部组件内部：

* 某条 bullet 是否展开为便利贴；
* bullet 的 hover / focus / pressed；
* Agent 小人的局部过渡动画；
* 当前是否显示选区工具条；
* 选区备注输入框的临时内容；
* 某个 hunk 是否处于局部聚焦高亮；
* 某个改动是否临时展开查看更多上下文；
* 文稿单元编辑器内部的草稿文本、光标位置、滚动位置；
* bullet rail 的局部排布结果；
* 各类局部浮层的可见性、位置与入退场动画。

这些状态的共同特征是：

* 不改变整页语义；
* 生命周期短；
* 主要服务于局部反馈与局部操作连续性。

### 7.4 判断标准

判断一个状态是否应提升到顶层，可以使用两个问题：

1. 这个状态变化会不会改变整页允许什么、不允许什么？
2. 这个状态变化在切到别的模式后是否仍必须保持一致？

若答案为“是”，通常应由顶层持有。
若答案为“否”，通常应保留在局部组件内部。

---

## 8. 推荐的前端组件层次

组件层次应按“阅读面 + 附着层 + 状态接管”组织。

参考结构如下：

```text
BlackboardPage
  PageChrome
  ReadingSurface
    DocumentScroller
      DocumentView
        DocumentUnitRenderer[]
    EdgeLayer
      BulletRail
      AgentAvatar
      SelectionAffordance
      InlineBulletPopover
    ReviewOverlay
    ProceedOverlay
  HistoryPreviewPage
  ClosedStatePage
```

### 8.1 BlackboardPage

`BlackboardPage` 负责：

* 顶层状态切换；
* 全局数据装配；
* 顶层 guard；
* 不同整页态之间的边界管理。

它不应直接承担复杂局部交互细节。

### 8.2 PageChrome

`PageChrome` 是极简固定顶栏，而不是应用 shell。

它只承载：

* 当前版本信息；
* `Proceed`；
* 历史入口；
* 关闭入口；
* 当前是否处于 `reviewing` 的弱提示。

除 `Proceed` 外，其余全局动作都应弱化，不应抢夺正文中心。

### 8.3 ReadingSurface

`ReadingSurface` 是默认主舞台。

它定义整页文稿阅读气质，而不是一个被其他面板包围的中间区块。

### 8.4 DocumentScroller

`DocumentScroller` 负责：

* 稳定滚动上下文；
* 提供锚点定位基准；
* 为 edge layer 与 overlay 提供对齐基础；
* 保持同一篇文稿在不同状态下的空间连续性。

### 8.5 EdgeLayer

`EdgeLayer` 是依附正文边缘的逻辑层。

它的目标不是形成可见分区，而是统一管理：

* bullet rail；
* Agent 小人；
* 选区附着能力；
* 局部便利贴浮层。

### 8.6 ReviewOverlay

`ReviewOverlay` 只在 `reviewing` 时出现。

规则：

* 默认先以 `Flow Review` 组织；
* 当用户手动开启高级审阅时，切到 `PR Review` 聚焦组织；
* 始终共享同一份 `reviewChangeSet`；
* 不创造第二份候选正文。

### 8.7 HistoryPreviewPage

`HistoryPreviewPage` 是完整只读页面态。

它不是：

* drawer；
* modal；
* side sheet；
* 常驻历史侧栏。

它应延续文稿阅读语言，只是内容来源切换为历史版本快照。

---

## 9. 页面原则与明确禁区

### 9.1 页面原则

以下原则应视为硬约束：

* `active` 状态下，页面首先必须表现为全屏文档阅读态；
* 正文是唯一持续占据视觉中心的对象；
* 所有协作能力都只能附着在正文边缘或正文表面生长出来；
* `Flow Review` 必须保持“仍在读整篇文稿”的感受；
* `PR Review` 必须表现为“同一篇待审阅文稿中的局部精确控制”；
* `history_preview` 必须是整页切入的只读历史态；
* 顶层页面状态只守住整页语义边界，局部交互状态尽量留在局部组件。

### 9.2 明确禁区

以下方向应明确禁止：

* 左右分栏式主布局；
* “正文区 + 侧栏区 + 审阅区 + 历史区”的并列工作台；
* 会持续挤压正文宽度的常驻面板；
* 重边框、重模块盒子、明显区域切割线；
* 让 `bullet rail` 长成第二列内容流；
* 让 `PR Review` 长成独立页面或独立候选内容树；
* 让 `history preview` 以 drawer、modal、side sheet 的形式出现；
* 将 hover、展开、浮层、局部聚焦等短生命周期 UI 细节提升成顶层页面状态。

---

## 10. 总结

Blackboard 的前端不是一个带文档区的协作应用，而是一份全屏文稿阅读界面；编辑、批注、审阅、历史都只是在这份文稿上自然生长出的协作状态。

这份结构定义的目标不是让页面“功能齐全”，而是让页面始终保持：

* 阅读天然；
* 协作自然；
* 状态清楚；
* 空间纯净。
