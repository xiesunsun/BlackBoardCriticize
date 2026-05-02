# 文档组织说明

本项目的文档现在按“文档承担的角色”分类，而不是全部平铺在 `docs/` 根目录下。

这样做的目标有两个：

1. 让读者一眼判断一份文档是在定义产品、定义模型、定义契约，还是只是研究过程。
2. 让后续新增文档时有明确归属，避免 `docs/` 再次演变成同层堆放区。

## 当前结构

```text
docs/
  README.md
  01-product/
  02-models/
  03-contracts/
  04-design/
  90-research/
  99-internal/
```

## 各目录职责

### `docs/01-product/`

存放产品定义文档，回答“我们要做什么、支持什么、不支持什么、用户怎样使用”。

当前包括：

- `PRD.md`
- `Feature-Spec.md`
- `Product-Interaction-State-Machine.md`

### `docs/02-models/`

存放核心模型文档，回答“系统里有哪些关键对象，以及它们的边界、不变量和展示语义是什么”。

当前包括：

- `Domain-Model.md`
- `Document-Presentation-Model.md`

### `docs/03-contracts/`

存放系统契约文档，回答“前后端、Agent 与 backend 之间如何对接，字段和命令如何定义”。

当前包括：

- `Frontend-Backend-Protocol.md`
- `Agent-CLI.md`
- `Schema-Appendix.md`

### `docs/04-design/`

存放设计层文档，回答“在不直接定义协议真相的前提下，页面结构和协作工作流如何设计”。

当前包括：

- `Frontend-UI-Structure.md`
- `Blackboard-Collaboration-Skill-Spec.md`

### `docs/90-research/`

存放调研、推导和草稿类文档。

这些文档有参考价值，但默认不视为当前正式规范。

当前包括：

- `Agent-CLI-Frontend-Protocol-Research.md`

### `docs/99-internal/`

存放团队内部资料，例如计划和过程文档。

这些内容服务于团队协作，不作为产品正式文档体系的主入口。

## 阅读建议

如果是第一次了解项目，建议按下面顺序阅读：

1. `docs/01-product/PRD.md`
2. `docs/01-product/Feature-Spec.md`
3. `docs/01-product/Product-Interaction-State-Machine.md`
4. `docs/02-models/Domain-Model.md`
5. `docs/02-models/Document-Presentation-Model.md`
6. `docs/03-contracts/Frontend-Backend-Protocol.md`
7. `docs/03-contracts/Agent-CLI.md`
8. `docs/03-contracts/Schema-Appendix.md`
9. `docs/04-design/Frontend-UI-Structure.md`
10. `docs/04-design/Blackboard-Collaboration-Skill-Spec.md`

## 后续新增文档时的放置规则

- 产品目标、范围、交互规则，放 `docs/01-product/`
- 领域对象、展示对象、不变量，放 `docs/02-models/`
- 协议、schema、命令、事件、接口边界，放 `docs/03-contracts/`
- 页面结构、实现设计、协作流程设计，放 `docs/04-design/`
- 调研、草稿、方案比较、推导过程，放 `docs/90-research/`
- 内部计划、执行记录、辅助资料，放 `docs/99-internal/`

## 维护原则

- `docs/` 根目录只保留入口文档和分类目录，不再直接堆放主题文档
- 研究文档与正式规范分开存放，避免引用时混淆
- 若一份文档开始承担正式规范职责，应从 `90-research/` 移入对应正式目录
