# couchbase/mcp-server-couchbase

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/couchbase/mcp-server-couchbase) · [官网](https://docs.couchbase.com/mcp-server/1.1/reference/common-overview.html) · 组织维护

**让 Claude、Cursor 等 MCP 客户端连接操作 Couchbase 数据库的服务器**

Couchbase 官方维护的自托管 MCP 服务器，以 PyPI 包与 Docker 分发，将 MCP 客户端接入 Capella 或自管 Couchbase 集群以及 Operational Insights 集群。提供两个子命令服务器：operational 含 52 个工具（集群健康、schema、KV、SQL++ 查询、索引、全文与向量搜索），operational-insights 含 13 个工具。默认只读模式，写工具不加载且修改性查询被拦截；支持 STDIO 与 Streamable HTTP（可选 OAuth 2.1）传输、mTLS 认证与审计日志。企业支持需许可 Couchbase AI Data Plane。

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

- operational 服务器提供 52 个工具，覆盖集群健康、KV、SQL++、索引与向量搜索
- 默认只读模式，写工具不加载，可禁用单个工具或要求用户确认
- 支持 STDIO 与 Streamable HTTP 传输，HTTP 可配 OAuth 2.1 与审计日志
- 支持用户名密码或 mTLS 客户端证书两种认证方式

## 适用场景

- 在 Claude Desktop 或 Cursor 中用自然语言查询 Couchbase 集群的 schema 与文档
- 排查慢查询并获取索引优化建议
- 生产环境通过 HTTP+OAuth 共享部署并保留审计日志

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Couchbase MCP Server is a self-hosted MCP Server that allows AI agents to connect to and interact with data in Couch
> L5: Couchbase MCP Server is distributed as a Python Package Index (PyPI) package and via Docker. Enterprise support for 
> L23: - **Any MCP client** — tested with Claude Desktop, Cursor, Windsurf, VS Code and JetBrains AI Assistant/Junie.

## 星数曲线

```mermaid
xychart-beta
    title "couchbase/mcp-server-couchbase 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-11 34 → 2026-12-10 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9c1cc9c5a491` · [字段定义](../../DATASET.md)*
