# NVIDIA/auto-ontology

⭐ 21,185 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/NVIDIA/auto-ontology) · 组织维护

**为 agent 工作流构建语义本体层的 Python 框架**

NVIDIA 开源的 Python 库：从 schema、元数据、查询历史自动起草本体（概念/映射/关系/指标/血缘/认证六类元素），经专家在 UI 或 API 中修订认证后，通过 MCP 服务器、REST API 与 agent skills 提供给任意 agent 使用，回答附带 SQL 与执行步骤。内含 Build/Answer/Evaluate/Exchange 四个工具组，后端为 Next.js 前端加 FastAPI、Postgres+pgvector、FastMCP 等多服务架构，支持十种数据源接入，并可通过 Apache Ossie YAML 导入导出语义模型。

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

- 从 schema、键与查询历史自动起草本体，专家认证后生效
- 通过 MCP、REST API 与 agent skills 三种方式向 agent 提供语义上下文
- 每个回答返回 SQL 与执行步骤，支持 retrieve/run_sql/submit 工具循环
- 以 Ossie YAML 导入导出，接入 PostgreSQL/MySQL/Snowflake 等 10 种数据源

## 适用场景

- 为企业数据仓库搭建 text-to-SQL 语义层并接入现有 agent
- 为业务术语与指标建立统一、可认证、可血缘追溯的定义
- 在接入本体前后对比评测 agent 的 SQL 准确率提升

## 场景标签

`数据分析` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L10: NVIDIA Auto Ontology is an open library that drafts an ontology from existing context (schemas, metadata, query his
> L20: - **Answer:** serve that context to any agent through MCP, the REST API, or
> L134: |MCP server|FastMCP|Read-only agent tools over the public API|3003|

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/auto-ontology 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 17322 --> 21536
    line [17673, 18260, 18803, 19020, 19175, 19355, 19466, 19595, 19788, 19906, 19965, 20016, 20076, 20221, 20289, 20436, 20518, 20569, 20627, 20736, 20798, 20871, 20928, 20972, 21009, 21056, 21185]
```

2026-12-01 17,673 → 2026-12-31 21,185（+3,512）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e052b8799e92` · [字段定义](../../DATASET.md)*
