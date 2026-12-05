# pgEdge/pgedge-postgres-mcp

⭐ 253 · Go · PostgreSQL · 推送 2026-12-04 · [GitHub](https://github.com/pgEdge/pgedge-postgres-mcp) · [官网](https://docs.pgedge.com/pgedge-postgres-mcp-server) · 组织维护

**PostgreSQL MCP 服务器，让 LLM 客户端以自然语言查询数据库**

pgEdge 的 PostgreSQL MCP 服务器：向 MCP 兼容客户端（Claude Desktop/Cursor/CLI/Web UI 等）提供对 PostgreSQL 的 SQL 查询能力，附带的 Natural Language Agent 支持用自然语言生成 SQL。默认只读事务保护，支持 BM25+MMR 混合搜索、嵌入生成、用户与 token 认证、TLS、HTTP 模式。声明仅适用于内部工具与可信用户环境，不面向公开应用；要求 PostgreSQL 14+，以 Docker 或源码构建（Go）方式部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | PostgreSQL |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议向兼容客户端提供 PostgreSQL 查询能力
- 默认只读事务与 TLS、用户/token 认证等安全机制
- 支持 BM25+MMR 混合搜索与嵌入生成工具
- 提供 Go CLI 客户端与 React Web UI 两种交互界面

## 适用场景

- 在开发工作流中用自然语言查询内部数据库
- 为 Claude Desktop/Cursor 等 MCP 客户端接入 PostgreSQL
- 团队内部部署带认证与只读保护的数据库查询服务

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L75: The pgEdge Postgres Model Context Protocol (MCP) server enables
> L76: SQL queries against PostgreSQL databases through MCP-compatible
> L77: clients. The Natural Language Agent provides supporting
> L78: functionality that allows you to use natural language to form

## 星数曲线

```mermaid
xychart-beta
    title "pgEdge/pgedge-postgres-mcp 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 240 --> 254
    line [243, 241, 245, 246, 247, 248, 249, 250, 251, 252, 253, 253]
```

2026-11-02 243 → 2026-12-05 253（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `04105b463438` · [字段定义](../../DATASET.md)*
