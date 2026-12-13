# rush-db/rushdb

⭐ 393 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/rush-db/rushdb) · [官网](https://rushdb.com) · 组织维护

**面向 AI 应用的单二进制数据库：同一记录上提供图、向量与分析**

一个 Rust 编写的数据库引擎，将嵌套 JSON、CSV、SQL INSERT、Cypher 等写入存为带类型的图记录，同一记录支持关系查询、向量/BM25/混合检索与聚合，无需第二个存储。每次写入更新标签、字段、类型与值的实时 schema 目录，agent 查询前可先读取真实字段名而非猜测。通过 HTTP、PostgreSQL wire 协议、Bolt、gRPC 或 MCP 连接，提供 Python/TypeScript SDK 与 MCP server。可自托管（Apache-2.0），另提供托管版 RushDB Cloud，附带 dashboard、托管嵌入、自然语言搜索等云专属功能。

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

- 同一记录上提供图查询、向量/BM25/混合搜索与聚合
- 每次写入更新的实时 schema 目录，agent 查询前读取真实字段与值
- 单进程提供 HTTP、PostgreSQL wire、gRPC 与 Bolt 四种接入面，另有 MCP server
- 写入自动推断类型，嵌套对象转为关联记录，无需迁移

## 适用场景

- 为 agent 记录按用户/会话范围划分的记忆并可溯源
- 企业知识库与 RAG：多源数据按共享键关联，检索后引用具体记录
- 应用内置 AI 搜索：文本与向量索引随写入实时更新
- 让 agent 读取 schema 后编写可复跑的 SQL/Cypher 数据分析

## 场景标签

`数据分析` `RAG` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Graph, vector and analytics on the same records. Every write keeps a live schema of labels, fields and values, so 
> L24: over HTTP, the PostgreSQL wire protocol, Bolt, gRPC or MCP, from the SDKs or
> L144: - **Agent memory.** Memories are records scoped by user, agent or session and

## 星数曲线

```mermaid
xychart-beta
    title "rush-db/rushdb 星数(近 17 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13"]
    y-axis "stars" 349 --> 397
    line [353, 367, 373, 374, 375, 376, 380, 383, 382, 383, 386, 387, 388, 389, 392, 393, 393]
```

2026-11-14 353 → 2026-12-13 393（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `93262bc9e5c0` · [字段定义](../../DATASET.md)*
