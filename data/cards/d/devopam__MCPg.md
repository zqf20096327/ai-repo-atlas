# devopam/MCPg

⭐ 17 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/devopam/MCPg) · [官网](https://devopam.github.io/MCPg/) · 组织维护

**给 AI agent 安全查询运维 Postgres 的 MCP 服务器**

面向 PostgreSQL 的 Model Context Protocol 服务器，让 AI agent 检查、查询、操作与调优数据库，提供 294 个工具，覆盖目录内省、查询智能、自然语言转 SQL、结构 diff、混合搜索、图查询、数据迁移与在线运维。默认只读，用户 SQL 经 AST 白名单校验后才执行；DDL、shell、LISTEN/NOTIFY 需显式开启。支持 stdio 与 HTTP/SSE 传输、连接池、多租户 SET ROLE、Prometheus 指标、审计日志与 OIDC JWT 认证，通过环境变量配置，支持 PG 14–19。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 294 个工具覆盖查询、NL→SQL、索引调优、锁、vacuum、备份与迁移
- 默认只读 + AST 白名单校验，DDL/shell 等能力按 opt-in 开启
- stdio 与 HTTP/SSE 传输，含 Prometheus 指标与审计日志
- NL→SQL 内置 22 个 provider，可按调用切换

## 适用场景

- 让 Claude Desktop 或 IDE 中的 agent 查询与分析我的 Postgres 数据
- 通过自然语言排查慢查询并获取索引建议
- 以多租户方式为 SaaS 提供数据库访问通道
- 搭建 DBA 工具集执行 DDL、vacuum、备份等运维操作

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A production-grade Model Context Protocol
> L6: server for PostgreSQL.** It lets AI agents safely inspect, query, operate, and
> L58:  single MCP server. Agents don't have to switch tools to switch tasks.

## 星数曲线

```mermaid
xychart-beta
    title "devopam/MCPg 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2027-01-01"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-03 15 → 2027-01-01 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e86b40cdd472` · [字段定义](../../DATASET.md)*
