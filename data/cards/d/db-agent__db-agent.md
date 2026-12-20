# db-agent/db-agent

⭐ 31 · JavaScript · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/db-agent/db-agent) · [官网](https://db-agent.com) · 组织维护

**面向企业的自然语言转 SQL agent，带安全护栏**

最小化的自然语言到 SQL 系统：用户用英文提问，系统检索相关 schema 上下文，调用 LLM 生成 SQL，经 SELECT-only 校验层拦截写操作与管理语句，对目标数据库执行并返回结果，中间步骤全程可见。主实现为 Node.js/React 应用，可本地一条命令运行或部署到 Databricks Apps。附带 ontology 知识文件（schema 扫描自动起草并做准确性打分）、MCP 网关（按调用方密钥/预算/审计日志）、跨 agent 记忆（本地 JSONL 或 AWS S3 Vectors）以及基于结果集的基准评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SELECT-only 安全层在 SQL 到达数据库前拦截写/管理语句
- 支持任意 OpenAI 兼容 LLM（Databricks Model Serving、OpenAI、Groq、Ollama、LM Studio）
- SQL 后端覆盖 Databricks SQL、PostgreSQL/Lakebase、SQLite、DuckDB over MinIO
- 每条回答同时显示 LLM token 成本与仓库计算成本，昂贵查询需审批

## 适用场景

- 让业务人员用自然语言查询 Databricks/Snowflake/Postgres 数据仓库
- 通过 MCP 网关让 Claude Desktop、VS Code、Claude Code 以统一规则安全查询数据库
- 为 text-to-SQL 系统建立问题+标准 SQL 的基准评测与 CI 集成

## 场景标签

`数据分析` `Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L15: DB Agent is a minimal **natural-language-to-SQL system**. A user asks a question in plain English; DB Agent retriev
> L19: - **Text-to-SQL** — natural language to SELECT queries via any LLM
> L22: - **Any OpenAI-compatible LLM** — Databricks Model Serving, OpenAI, Groq, Ollama, LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "db-agent/db-agent 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-21 31 → 2026-12-20 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d4e37f613207` · [字段定义](../../DATASET.md)*
