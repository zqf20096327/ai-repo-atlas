# The-Heaven-Labs/aether-notebooks

⭐ 10 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/The-Heaven-Labs/aether-notebooks) · [官网](https://github.com/The-Heaven-Labs/aether-notebooks#readme) · 组织维护

**分析团队的协作用 SQL 数据笔记本平台，内置 AI agent 与仪表盘**

面向数据分析团队的协作式 SQL/数据笔记本平台：在同一个笔记本中连接并执行针对 Postgres、ClickHouse、OpenSearch、Databricks 的查询，通过 Yjs CRDT 支持多人实时编辑，内置可写查询、生成图表、探索数据的对话式 AI agent，支持 ECharts 图表与可分享仪表盘、ACL 权限、多租户、SSO/OIDC、审计日志，并可通过 MCP Server 将工具目录暴露给 OpenCode、Claude Code 等 MCP 客户端。Go 后端 + React 前端，提供 Docker Compose 与预编译二进制两种运行方式，运行需 Postgres 与 Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一笔记本内执行针对 Postgres/ClickHouse/OpenSearch/Databricks 的 SQL
- Yjs CRDT 多人实时协作编辑
- 内置对话式 AI agent：写查询、创建图表、探索数据
- 通过 MCP Server 暴露工具目录，支持 OAuth 2.1 或个人访问令牌

## 适用场景

- 团队协作编写与共享 SQL 分析笔记本
- 把查询结果组合成可分享的实时仪表盘
- 通过对话让 AI agent 代写查询并生成图表
- 企业多租户数据分析平台，接入 SSO 与审计日志

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A collaborative SQL/data notebook platform — think Jupyter for analytics,
> L16: - **SQL Notebooks** — Write and execute SQL against Postgres, ClickHouse, OpenSearch, or Databricks, all within the
> L18: - **AI Agent** — Built-in agent that can write queries, create charts, and explore your data conversationally

## 星数曲线

```mermaid
xychart-beta
    title "The-Heaven-Labs/aether-notebooks 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a99a7df700b9` · [字段定义](../../DATASET.md)*
