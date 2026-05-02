# Docs Index

本目录按“文档在项目中的角色”组织，而不是按前端、后端或作者来源平铺。

## 阅读顺序

如果你第一次了解项目，建议按下面顺序阅读：

1. `01-product/PRD.md`
2. `01-product/Feature-Spec.md`
3. `01-product/Product-Interaction-State-Machine.md`
4. `02-models/Domain-Model.md`
5. `02-models/Document-Presentation-Model.md`
6. `03-contracts/Frontend-Backend-Protocol.md`
7. `03-contracts/Agent-CLI.md`
8. `03-contracts/Schema-Appendix.md`
9. `04-design/Frontend-UI-Structure.md`
10. `04-design/Blackboard-Collaboration-Skill-Spec.md`

## 目录说明

### `01-product/`

回答“我们要做什么”。

包含产品目标、能力边界、关键流程和交互状态语义。

### `02-models/`

回答“系统里的核心对象是什么”。

包含领域模型和文稿展示模型，是产品语义与协议定义之间的中间层。

### `03-contracts/`

回答“系统边界之间如何对接”。

包含前后端协议、Agent CLI 合同和 schema 附录，属于实现阶段会直接依赖的规范文档。

### `04-design/`

回答“具体设计如何落地”。

包含页面结构设计和协作 skill 设计，这些文档会指导实现，但不直接充当线协议或领域真相。

### `90-research/`

存放调研、推导和草稿类文档。

这些文档可以帮助理解背景，但不应默认视为当前实现规范。

### `99-internal/`

存放团队内部过程文档，例如计划、执行记录和辅助资料。

这些内容不属于项目正式规范的一部分。

## 放置规则

- 新文档如果定义用户价值、范围、交互规则，放 `01-product/`
- 新文档如果定义核心对象、状态、不变量，放 `02-models/`
- 新文档如果定义命令、事件、字段、接口边界，放 `03-contracts/`
- 新文档如果定义页面结构、实现方案、协作工作流设计，放 `04-design/`
- 新文档如果只是调研、比较、草稿或推导过程，放 `90-research/`
- 团队私有计划或执行材料，放 `99-internal/`
