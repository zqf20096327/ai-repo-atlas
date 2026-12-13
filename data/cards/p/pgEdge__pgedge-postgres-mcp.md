# pgEdge/pgedge-postgres-mcp

⭐ 253 · Go · PostgreSQL · 推送 2026-12-11 · [GitHub](https://github.com/pgEdge/pgedge-postgres-mcp) · [官网](https://docs.pgedge.com/pgedge-postgres-mcp-server) · 组织维护

**让 MCP 客户端用自然语言查询 PostgreSQL 的服务器**

一个 PostgreSQL 的 MCP 服务器：通过 MCP 协议向 Claude Code、Claude Desktop、Cursor 等客户端暴露数据库查询能力，客户端提供语言模型，用户以自然语言提问、由客户端生成 SQL。功能覆盖只读事务保护、schema 分析、BM25+MMR 混合搜索、嵌入生成、HTTP/HTTPS 模式（OAuth 与 API token）、TLS、认证文件热重载。支持 Docker 镜像与源码构建（Go），要求 PostgreSQL 14+。README 注明不适用于面向公众的应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | PostgreSQL |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 /mcp/v1 端点提供 HTTP/HTTPS 共享访问，支持 OAuth 与 API token
- 默认所有查询在只读事务中运行
- 提供 BM25+MMR 混合搜索、嵌入生成与语义搜索引导式工作流
- GitHub Container Registry 提供预构建 Docker 镜像，支持 Docker Compose 部署

## 适用场景

- 让 Claude Desktop 或 Cursor 直接以自然语言查询团队数据库
- 为开发者工作流提供受只读保护的数据库探索与诊断
- 通过 HTTP 模式与 token 认证向内部多个用户提供共享查询服务

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L72: The pgEdge Postgres Model Context Protocol (MCP) server enables
> L81: > **Upgrading from 1.x:** Version 2.0.0 removes the bundled CLI
> L118: - **Tools** - Query execution, schema analysis, advanced hybrid

## 星数曲线

```mermaid
xychart-beta
    title "pgEdge/pgedge-postgres-mcp 星数(近 9 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-13"]
    y-axis "stars" 245 --> 254
    line [246, 247, 248, 249, 250, 251, 252, 253, 253]
```

2026-11-14 246 → 2026-12-13 253（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `484cf533d3ce` · [字段定义](../../DATASET.md)*
