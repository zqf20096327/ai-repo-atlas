# StarRocks/mcp-server-starrocks

⭐ 201 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/StarRocks/mcp-server-starrocks) · 组织维护

**连接 AI 助手与 StarRocks 数据库的 MCP 服务器**

官方 StarRocks MCP Server，在 AI 助手与 StarRocks 集群之间提供桥接：支持执行 SELECT 查询与 DDL/DML 命令、列出数据库与表、读取表结构与系统指标，并生成含列定义、行数与样例数据的表/库概览（内存缓存）。需 Python 3.11+、可访问的 StarRocks FE 服务与 uv；通过 stdio/SSE/HTTP 等 MCP 传输模式由 MCP host 启动，另可 Docker 部署，HTTP 模式可选接入多种身份认证提供方。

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

- 提供 read_query 与 write_query 两类 SQL 执行工具
- starrocks:// 与 proc:// 资源路径读取 schema 与内部指标
- 表/库概览内存缓存，可按需绕过
- 支持 stdio/sse/http/streamable-http 四种传输模式

## 适用场景

- 在支持 MCP 的 AI 助手中直接查询 StarRocks 数据
- 让 AI 探索数据库结构与表概览后再写查询
- 企业内网部署带认证的 MCP 数据库端点

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: # StarRocks Official MCP Server
> L5: The StarRocks MCP Server acts as a bridge between AI assistants and StarRocks databases. It allows for direct SQL ex
> L56: The MCP server is typically run via an MCP host. Configuration is passed to the host, specifying how to launch the 

## 星数曲线

```mermaid
xychart-beta
    title "StarRocks/mcp-server-starrocks 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-30"]
    y-axis "stars" 196 --> 202
    line [197, 198, 199, 200, 201, 201]
```

2026-12-01 197 → 2026-12-30 201（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `ef1f226af6c3` · [字段定义](../../DATASET.md)*
