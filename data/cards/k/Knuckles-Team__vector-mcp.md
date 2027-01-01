# Knuckles-Team/vector-mcp

⭐ 16 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Knuckles-Team/vector-mcp) · 组织维护

**面向 AI Agent 的向量库管理检索 MCP 服务器**

提供 Action-Routed 形式的 MCP 服务器，供 AI Agent/IDE 进行向量集合治理与语义、词法及融合检索。默认使用内置 medulla 引擎（本地零基础设施），可配置接入 PostgreSQL/pgvector、Qdrant、MongoDB Atlas、Couchbase、ChromaDB 等后端。支持 stdio、streamable-http、sse 三种传输方式，工具可经环境变量、CLI 参数或 HTTP 头动态启用/禁用以控制 LLM 上下文占用；含 Eunomia 授权模式与 OpenTelemetry 导出。发布于 PyPI，支持 Docker/Podman/uv 部署。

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

- 动态 Action-Routed 工具路由，支持 intent/condensed/verbose 多种工具面以控制 token 开销
- 多后端向量库支持：内置 medulla 默认引擎，可选 Postgres/Qdrant/Mongo/ChromaDB/Couchbase
- 运行时工具过滤：CLI、环境变量、HTTP SSE 头与查询参数多通道配置
- stdio/streamable-http/sse 三种传输及 Docker/Podman/uv 部署选项

## 适用场景

- 让 Cursor/Claude Desktop 等 IDE 中的 Agent 直接管理和检索向量集合
- 为 Agent 提供带权限控制的多后端向量检索通道
- 在受限上下文窗口中按需裁剪暴露给 LLM 的工具集

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L32: Action-routed MCP and agent interfaces for governed vector collection management and retrieval.
> L38: This server use dynamic Action-Routed tools to optimize token overhead and maximize IDE compatibility.

## 星数曲线

```mermaid
xychart-beta
    title "Knuckles-Team/vector-mcp 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1963faa080d7` · [字段定义](../../DATASET.md)*
