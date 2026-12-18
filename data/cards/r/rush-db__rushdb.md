# rush-db/rushdb

⭐ 393 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/rush-db/rushdb) · [官网](https://rushdb.com) · 组织维护

**面向 AI agent 的数据库：同一条记录支持图、向量与分析查询**

RushDB 是一个以单个 Rust 二进制发布的数据库引擎，Apache-2.0 许可。写入嵌套 JSON、CSV、Cypher、Mongo 风格文档或数据库变更流后，存储为带类型的图记录，同一批记录支持关系查询、向量/BM25/混合搜索与聚合。每次写入维护标签、字段、类型与值的实时 schema 目录，供 agent 查询前读取。接入方式包括 HTTP、PostgreSQL 线协议、Bolt、gRPC 与 MCP，另有 Python/TypeScript SDK。Windows 需 WSL2 或 Docker 运行。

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

- 图、向量、全文与分析查询作用于同一批记录，无需第二套存储
- 每次写入更新的实时 schema 目录，供 agent 读取真实字段与值
- 支持 HTTP、PostgreSQL 线协议、Bolt、gRPC 与 MCP 多种接入面
- 写入时自动类型推断，嵌套对象转为关联记录，无需迁移

## 适用场景

- 为 agent 提供带来源的记忆存储与召回
- 构建企业知识库与 RAG，检索结果附带可复跑的查询
- 应用内嵌 AI 搜索与助手的数据层
- schema 随写入演化的应用数据存储

## 场景标签

`RAG` `语义搜索` `向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The database for AI
> L24: over HTTP, the PostgreSQL wire protocol, Bolt, gRPC or MCP, from the SDKs or
> L144: - **Agent memory.** Memories are records scoped by user, agent or session and

## 星数曲线

```mermaid
xychart-beta
    title "rush-db/rushdb 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 373 --> 394
    line [374, 375, 376, 380, 383, 382, 383, 386, 387, 388, 389, 392, 393, 393]
```

2026-11-19 374 → 2026-12-18 393（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4a3f53e92d55` · [字段定义](../../DATASET.md)*
