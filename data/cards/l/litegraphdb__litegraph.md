# litegraphdb/litegraph

⭐ 136 · C# · 推送 2026-12-16 · [GitHub](https://github.com/litegraphdb/litegraph) · [官网](https://litegraphdb.com) · 个人维护

**面向 AI 应用的多模态属性图数据库：图/向量/MCP 一体**

一个属性图数据库，将图关系、标签、JSON 数据与向量搜索合并在同一持久层。可内嵌于 .NET 进程（SQLite/HnswLite）、独立 REST 服务器（PostgreSQL/pgvector）或无状态集群运行，提供原生图查询语言、图算法（PageRank/社区检测等）、全文检索、REST API、C#/Python/JavaScript SDK、Next.js 仪表盘、五种 provider 的图上 LLM 对话，以及 HTTP/TCP/WebSocket 三种传输的 MCP server 供 AI agent 调用。要求 .NET 8/10 SDK 或原生可执行文件；升级到 v10 后 PostgreSQL 部署强制要求 pgvector。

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

- 属性图与向量搜索合一持久层，SQLite（HnswLite）与 PostgreSQL（pgvector）两种后端
- MCP server 提供 HTTP/TCP/WebSocket 传输，供 AI agent 读取与操作图数据
- 图算法（centrality、PageRank、连通分量、社区检测）及 rustworkx/NetworkX 导出-计算-导入路径
- 提供 Docker Compose 部署：SQLite 单节点、PostgreSQL 单节点、多节点集群，含 Prometheus/Loki/Grafana

## 适用场景

- 为 RAG 应用持久化知识图谱并做向量检索
- 让 AI agent 通过 MCP 查询和修改图数据
- 需要图遍历、标签/JSON 属性与向量混合查询的应用后端
- 带仪表盘与监控的多节点图数据库集群部署

## 场景标签

`知识图谱` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: LiteGraph is a property graph database for applications that need graph relationships, tags, labels, JSON data, and 
> L22: - LLM chat over graph data with five provider types, SSE streaming, an in-process graph tool loop, and vector retri
> L23: - MCP server with HTTP, TCP, and WebSocket transports

## 星数曲线

```mermaid
xychart-beta
    title "litegraphdb/litegraph 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-07", "2026-12-22", "2026-12-23"]
    y-axis "stars" 132 --> 137
    line [133, 134, 135, 136, 136]
```

2026-11-24 133 → 2026-12-23 136（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `de635cfe8fc8` · [字段定义](../../DATASET.md)*
