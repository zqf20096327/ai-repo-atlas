# rush-db/rushdb

⭐ 393 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/rush-db/rushdb) · [官网](https://rushdb.com) · 组织维护

**面向 AI 应用的数据库：同一记录上图、向量与分析**

RushDB 是一个 Rust 单二进制数据库引擎（Apache-2.0），将嵌套 JSON、CSV、Cypher 等写入存储为带类型的图记录，同一记录支持关系查询、向量与 BM25 全文搜索及聚合，无需单独向量库。每次写入更新标签、字段、值构成的活模式目录，agent 查询前可读取以避免猜测字段名。通过 HTTP、PostgreSQL wire、Bolt、gRPC 或 MCP 接入，提供 Python/TypeScript SDK 与 MCP server。Windows 无原生支持，需 WSL 2 或 Docker。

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

- 图、向量（精确与 HNSW）、BM25 与混合搜索在同一记录上
- 写入即更新的活模式目录，提供 MCP 工具供 agent 读取
- 支持 SQL（PostgreSQL wire）、Gremlin、openCypher、ISO GQL 等多种查询语言
- 单二进制部署，提供 Docker、Helm、Homebrew、Cargo 等多种安装渠道

## 适用场景

- 为 agent 提供带来源回溯的记忆存储
- 构建公司知识库与 RAG，检索结果引用具体记录
- 在应用中内置 AI 搜索与助手，索引随写入保持最新
- 让 agent 读取模式目录后编写可复跑的 SQL/Cypher 分析查询

## 场景标签

`RAG` `语义搜索` `向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L24: over HTTP, the PostgreSQL wire protocol, Bolt, gRPC or MCP, from the SDKs or
> L184: |Local MCP (`@rushdb/mcp-server`, tools)|stdio: `npx -y @rushdb/mcp-server`|Direct mode to a self-hosted engine: `
> L209: This repository is the engine, and all of it is yours to self-host.

## 星数曲线

```mermaid
xychart-beta
    title "rush-db/rushdb 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 373 --> 394
    line [374, 375, 376, 380, 383, 382, 383, 386, 387, 388, 389, 392, 393, 393]
```

2026-11-18 374 → 2026-12-17 393（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `710d4ed0761e` · [字段定义](../../DATASET.md)*
