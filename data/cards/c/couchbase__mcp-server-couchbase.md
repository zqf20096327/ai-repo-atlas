# couchbase/mcp-server-couchbase

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/couchbase/mcp-server-couchbase) · [官网](https://docs.couchbase.com/mcp-server/1.1/reference/common-overview.html) · 组织维护

**连接 AI 代理与 Claude/Cursor 等 LLM 到 Couchbase 数据库的 MCP 服务器**

自托管的 MCP 服务器，提供三个子命令：operational 连接 Capella 或自管 Couchbase 集群（52 个工具，覆盖集群健康、Schema、KV、SQL++、索引、全文与向量搜索、查询性能），operational-insights 连接 Operational Insights 集群（13 个工具），agent-memory 为预览状态。默认只读模式（写入工具不加载、修改数据的查询被阻断），可按工具禁用或要求用户确认；支持 STDIO 与 Streamable HTTP 传输及 OAuth 2.1，认证支持用户名密码、mTLS 与 JWT。企业支持需许可 Couchbase AI Data Plane。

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

- 三个 MCP 服务器：operational（52 工具）、operational-insights（13 工具）、agent-memory（预览）
- 默认只读安全模式，可细粒度禁用工具或要求用户确认
- STDIO 与 Streamable HTTP 传输，HTTP 模式支持 OAuth 2.1（任意 JWKS IdP）
- 认证方式含密码、mTLS 客户端证书与 JWT 短期令牌（支持按用户令牌交换）

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端直接查询和操作 Couchbase 数据
- 在只读模式下让 LLM 检查集群健康、Schema 与慢查询
- 企业共享部署中通过 OAuth 实现按用户身份的数据库访问

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Couchbase MCP Server
> L3: Couchbase MCP Server is a self-hosted MCP Server that allows AI agents to connect to and interact with data in Couch
> L23: - **Any MCP client** — tested with Claude Desktop, Cursor, Windsurf, VS Code and JetBrains AI Assistant/Junie.

## 星数曲线

```mermaid
xychart-beta
    title "couchbase/mcp-server-couchbase 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-23 34 → 2026-12-22 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bece1e07254d` · [字段定义](../../DATASET.md)*
