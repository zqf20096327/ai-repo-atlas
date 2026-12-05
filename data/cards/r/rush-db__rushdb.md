# rush-db/rushdb

⭐ 388 · Rust · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/rush-db/rushdb) · [官网](https://rushdb.com) · 组织维护

**面向 AI agent 的数据库：图、向量与分析同库，提供实时 schema**

单二进制 Rust 数据库引擎，将 JSON、CSV、SQL INSERT、Cypher 或 Mongo 风格写入的数据存为带类型的图记录，同一批记录支持关系查询、向量与 BM25 混合搜索及聚合。每次写入更新标签、字段、类型的目录（live schema），agent 查询前先读取真实字段而非猜测。通过 HTTP、PostgreSQL wire、Bolt、gRPC 或 MCP 接入，提供 Python/TypeScript SDK、MCP server 与 agent skills。Apache-2.0，可自托管；另有 RushDB Cloud 提供托管嵌入、自然语言搜索等附加功能。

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

- 图、向量与全文搜索、聚合作用于同一批记录，无需第二存储
- 每次写入维护 live schema 目录，agent 查询前读取真实字段
- 兼容 PostgreSQL wire 协议、openCypher、Gremlin、ISO GQL 等查询语言
- 提供 MCP server、LangChain/LlamaIndex 集成与 agent memory providers

## 适用场景

- 为 agent 提供带来源的记忆存储（按用户/会话作用域）
- 搭建引用数据记录的公司知识库与 RAG
- agent 读取 schema 后编写 SQL/Cypher 做数据分析
- 推送嵌套 JSON 且 schema 随写入演进的应用数据层

## 场景标签

`Agent 记忆` `RAG` `数据分析` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The database for AI
> L23: fields, types and values that exist, so an agent queries real fields. Connect
> L144: - **Agent memory.** Memories are records scoped by user, agent or session and
> L157: - **Agentic data analytics.** The agent reads which labels and fields exist and

## 星数曲线

```mermaid
xychart-beta
    title "rush-db/rushdb 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 319 --> 394
    line [326, 325, 327, 328, 341, 353, 367, 373, 374, 375, 376, 380, 383, 382, 383, 386, 387, 388]
```

2026-11-02 326 → 2026-12-05 388（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e758c53ec55c` · [字段定义](../../DATASET.md)*
