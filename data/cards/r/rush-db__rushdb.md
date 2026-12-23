# rush-db/rushdb

⭐ 393 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/rush-db/rushdb) · [官网](https://rushdb.com) · 组织维护

**面向 AI 应用的数据库：同一记录上的图、向量与分析**

RushDB 是一个以单个 Rust 二进制分发的数据库引擎（Apache-2.0），将嵌套 JSON、CSV、SQL、Cypher 等写入存储为带类型的关系记录，同一批记录支持图查询、向量/BM25 混合搜索与聚合。每次写入更新实时的 schema 目录（标签、字段、取值），agent 在查询前先读取该目录以获得真实字段名。通过 HTTP、PostgreSQL wire 协议、Bolt、gRPC 或 MCP 接入，提供 Python/TypeScript SDK 与 MCP server。面向构建 agent 记忆、RAG、分析应用的开发者。Windows 原生不支持，需 WSL 2 或 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同一存储上提供图查询、向量（精确/HNSW）、BM25 全文与混合搜索及聚合
- 每次写入更新的 live schema 目录，agent 查询前可读取标签、字段与取值
- 多协议接入：HTTP、PostgreSQL wire、Bolt、gRPC 与 MCP（本地与托管）
- 单 Rust 二进制部署，支持 Docker Compose、Helm、cloud-init 等多种部署方式

## 适用场景

- 为 agent 存储带来源的记忆记录并按用户/会话检索
- 把文档、CRM、账单数据合入同一图后做带过滤的 RAG 检索
- 用 SQL、Cypher 或聚合让 agent 直接做数据分析并留下可复跑查询
- 无需迁移地写入任意 JSON，让应用 schema 随数据演进

## 场景标签

`Agent 记忆` `RAG` `语义搜索` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Graph, vector and analytics on the same records. Every write keeps a live schema of labels, fields and values, so 
> L22: store to keep in sync. Every write also updates a catalog of the labels,
> L144: - **Agent memory.** Memories are records scoped by user, agent or session and

## 星数曲线

```mermaid
xychart-beta
    title "rush-db/rushdb 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-23"]
    y-axis "stars" 379 --> 394
    line [380, 383, 382, 383, 386, 387, 388, 389, 392, 393, 393]
```

2026-11-24 380 → 2026-12-23 393（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `be261a6b3bcc` · [字段定义](../../DATASET.md)*
