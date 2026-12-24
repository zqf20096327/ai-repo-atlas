# NVIDIA/auto-ontology

⭐ 20,928 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/NVIDIA/auto-ontology) · 组织维护

**从已有数据自动起草本体，供 agent 通过 MCP/API 查询**

NVIDIA 开源的 Python 库：从 schema、元数据、查询历史中起草语义本体（概念、映射、关系、指标、血缘、认证六类元素），经专家认证后通过 MCP、CLI、REST API 提供给任意 agent 使用。四个工具包覆盖构建、应答、评测、导入导出（Apache Ossie YAML）。首次使用场景为 text-to-SQL。需要 Postgres+pgvector 存储本体，服务含前端、后端、摄取、MCP server 四个组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 schema/元数据/查询历史自动起草本体，专家认证后复用
- 通过 MCP server、REST API 与 agent skills 三种方式接入任意 agent
- 每条答案返回其 SQL 与推理步骤，支持血缘溯源
- 兼容 Apache Ossie 语义模型交换标准

## 适用场景

- 为 text-to-SQL agent 提供业务术语与口径的语义层
- 多来源数据概念定义冲突时的统一治理
- 评测本体给 agent 准确率带来的提升

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: NVIDIA Auto Ontology is an open library that drafts an ontology from existing context (schemas, metadata, query his
> L132: |Backend|FastAPI (Python 3.12+), LangChain|Text-to-SQL agent, catalog, ontology APIs|3001|
> L160: The MCP server gives any MCP client read-only

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/auto-ontology 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 14046 --> 21491
    line [14666, 14931, 15031, 15672, 16705, 17673, 18260, 18803, 19020, 19175, 19355, 19466, 19595, 19788, 19906, 19965, 20016, 20076, 20221, 20289, 20436, 20518, 20569, 20627, 20736, 20798, 20871]
```

2026-11-25 14,666 → 2026-12-24 20,871（+6,205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2627cdcd218b` · [字段定义](../../DATASET.md)*
