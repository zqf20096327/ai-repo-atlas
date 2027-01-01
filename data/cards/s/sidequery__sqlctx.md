# sidequery/sqlctx

⭐ 154 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/sidequery/sqlctx) · [官网](https://sqlctx.com) · 组织维护

**开源语义运行时：统一指标定义并供 SQL/CLI/BI/AI agent 查询**

语义层运行时，支持将已有语义模型（Power BI TMDL/DAX、Cube、dbt MetricFlow、LookML、Hex、Rill、Superset、Omni、BSL、GoodData LDM、Snowflake Cortex、Malloy、Apache Ossie、AtScale SML、ThoughtSpot TML 等）导入，或以 YAML/语义 SQL DDL/Python 原生编写；查询接口覆盖 SQL、CLI、Python、HTTP/Arrow、PostgreSQL wire 协议、Jupyter widget、TypeScript/WASM 与 MCP。运行于 DuckDB、MotherDuck、PostgreSQL、BigQuery、Snowflake、ClickHouse、Databricks、Spark SQL 等数据仓库。提供 Rust 引擎（CPython 3.11+ 常见平台），带 web UI、CLI 校验与 golden test，可 Docker 部署，并附带 Claude Code 与 Codex 的插件（modeler/webapp-builder 两个技能）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容导入 15+ 种语义模型格式并自动检测
- PostgreSQL wire 协议、HTTP API（JSON/Arrow）、MCP 等多种消费接口
- 自动跨模型 JOIN、SQLGlot 重写、预聚合路由与谓词下推
- 附带 Claude Code / Codex 插件（modeler、webapp-builder）

## 适用场景

- 把散落在 Cube/LookML/dbt 等工具里的指标定义统一治理后一处查询
- 通过 PostgreSQL 协议接 Tableau/DBeaver 等 BI 工具
- 让 AI agent 经 MCP 查询受治理的业务指标
- 用 uvx 一条命令从 CSV/Parquet 数据生成语义模型并跑通首个查询

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: sqlctx is an open-source semantic runtime. Define governed metrics once—or import the semantic models you already ha
> L8: - **Consume metrics anywhere:** semantic SQL, CLI, Python, HTTP/Arrow, PostgreSQL wire protocol, MCP, notebooks, Typ
> L348: sqlctx ships a plugin bundle with Claude Code and Codex metadata for two skills:

## 星数曲线

```mermaid
xychart-beta
    title "sidequery/sqlctx 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 144 --> 155
    line [145, 147, 148, 149, 150, 152, 153, 154, 154]
```

2026-12-03 145 → 2027-01-01 154（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9604bd36bc25` · [字段定义](../../DATASET.md)*
