# litegraphdb/litegraph

⭐ 135 · C# · 推送 2026-12-08 · [GitHub](https://github.com/litegraphdb/litegraph) · [官网](https://litegraphdb.com) · 组织维护

**面向应用的属性图数据库：图+向量+MCP 一体化持久层**

属性图数据库，将节点边关系、标签、JSON 数据与向量搜索集中在同一持久层。可作为 .NET 库嵌入进程，或以 REST 服务器运行，配套 C#/Python/JavaScript 官方 SDK、Next.js 仪表盘与 MCP 服务器（HTTP/TCP/WebSocket）。存储后端为 SQLite（内置 HnswLite 向量索引）或 PostgreSQL+pgvector（支持多节点集群）。内置原生图查询语言、图算法、全文检索，以及基于图数据的 LLM 聊天工具循环。需 .NET SDK 从源码运行，或发布为 Native AOT 原生可执行文件免运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图、向量、全文搜索与 JSON 数据在同一持久层
- SQLite 嵌入模式与 PostgreSQL+pgvector 多节点集群两种后端
- 内置 MCP 服务器，AI 代理可通过工具调用读写图数据
- 提供 C#/Python/JavaScript 官方 SDK 与 Docker Compose 部署

## 适用场景

- 为 LLM 应用提供图结构与向量的持久化与检索
- 让 AI 代理通过 MCP 直接操作知识图谱
- 部署带认证、RBAC 与可观测性的图数据库服务

## 场景标签

`知识图谱` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: LiteGraph is a property graph database for applications that need graph relationships, tags, labels, JSON data, and 
> L22: - LLM chat over graph data with five provider types, SSE streaming, an in-process graph tool loop, and vector retri
> L23: - MCP server with HTTP, TCP, and WebSocket transports

## 星数曲线

```mermaid
xychart-beta
    title "litegraphdb/litegraph 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-27", "2026-12-07", "2026-12-12"]
    y-axis "stars" 132 --> 136
    line [133, 134, 135, 135]
```

2026-11-13 133 → 2026-12-12 135（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c0db95a92c70` · [字段定义](../../DATASET.md)*
