# NVIDIA/auto-ontology

⭐ 21,219 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/NVIDIA/auto-ontology) · 组织维护

**给 agent/数据团队从 schema 起草语义本体，提供可解释 text-to-SQL 上下文**

NVIDIA 开源的 Python 框架，从数据库 schema、元数据与查询历史自动起草本体（概念、映射、关系、SQL 度量、血缘、认证六类元素），经专家在 UI/MCP 中测试、修订与认证后，通过 MCP、REST API 与 agent skills 提供给任意 agent 使用；回答返回 SQL 与推理步骤。支持 10 种数据源，用 pgvector 存嵌入，可按 Apache Ossie YAML 导入导出。官方评测仓库在有无本体两种条件下对比同一模型的准确率提升；部署需 Postgres 17，认证密钥 AUTH_SECRET 为必填。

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

- Build/Answer/Evaluate/Exchange 四个工具包：起草、服务、评测、Ossie 互操作
- MCP server 提供只读工具（search_terms/get_term/ask_question 等），按用户权限运行
- 每条答案附 SQL 与步骤，SQL 名字在运行前对照 catalog 校验
- 支持 PostgreSQL/MySQL/Oracle/Databricks/Snowflake/ClickHouse 等 10 种数据源

## 适用场景

- 为多源、定义冲突的企业数据建统一语义层供 agent 查询
- 在 agent 工作流中用 MCP 检索业务术语与复核过的 SQL 度量
- 用公开基准或自有问题集评测本体带来的准确率提升

## 场景标签

`数据分析` `知识图谱` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L10: NVIDIA Auto Ontology is an open library that drafts an ontology from existing context (schemas, metadata, query his
> L20: - **Answer:** serve that context to any agent through MCP, the REST API, or
> L132: |Backend|FastAPI (Python 3.12+), LangChain|Text-to-SQL agent, catalog, ontology APIs|3001|

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/auto-ontology 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18562 --> 21460
    line [18803, 19020, 19175, 19355, 19466, 19595, 19788, 19906, 19965, 20016, 20076, 20221, 20289, 20436, 20518, 20569, 20627, 20736, 20798, 20871, 20928, 20972, 21009, 21056, 21185, 21219, 21219]
```

2026-12-03 18,803 → 2027-01-02 21,219（+2,416）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `08ba542c3d98` · [字段定义](../../DATASET.md)*
