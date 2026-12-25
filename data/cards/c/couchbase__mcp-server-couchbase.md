# couchbase/mcp-server-couchbase

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/couchbase/mcp-server-couchbase) · [官网](https://docs.couchbase.com/mcp-server/1.1/reference/common-overview.html) · 组织维护

**自托管 MCP 服务器，让 AI 客户端连接 Couchbase/Capella 数据**

自托管的 Model Context Protocol 服务器，供 AI agent 与 MCP 客户端（如 Claude Desktop、Cursor）连接 Couchbase Server（Capella 或自管）及 Operational Insights 集群。包含三个子命令：operational（52 个工具：集群健康、schema、KV、SQL++、索引、全文与向量搜索）、operational-insights（13 个工具）、agent-memory（preview）。默认只读模式，写工具不加载，可按工具禁用；支持 STDIO 与带 OAuth 2.1 的 Streamable HTTP 传输；认证支持密码、mTLS 证书与 JWT。以 PyPI 包与 Docker 镜像分发，企业支持需授权 Couchbase AI Data Plane。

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

- 默认只读模式与细粒度工具禁用，写工具默认不加载
- STDIO 与 Streamable HTTP 双传输，HTTP 支持 OAuth 2.1（JWKS IdP）
- operational 服务器提供 52 个工具，覆盖查询、索引、向量搜索与性能分析
- 认证支持密码、mTLS 与 JWT（含按用户的 RFC 8693 token exchange）

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端查询 Couchbase 集群的 schema 与文档
- 用自然语言检查集群健康状态与最慢查询
- 共享部署中以 OAuth 按用户身份做细粒度数据访问

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Couchbase MCP Server is a self-hosted MCP Server that allows AI agents to connect to and interact with data in Couch
> L35: This package ships three MCP servers. Each one is started by its own subcommand, connects to a different kind of cl
> L43: |Tools|52 — cluster health, schema, KV, SQL++, indexes, full-text and vector search, query performance|13 — schema,

## 星数曲线

```mermaid
xychart-beta
    title "couchbase/mcp-server-couchbase 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-26 34 → 2026-12-25 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b4740b1b4ff1` · [字段定义](../../DATASET.md)*
