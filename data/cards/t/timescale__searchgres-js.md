# timescale/searchgres-js

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/timescale/searchgres-js) · 组织维护

**在自有 PostgreSQL 中提供 BM25+向量+RRF 混合检索的 TS 库**

searchgres.js 是 TypeScript 库，在用户自有的 PostgreSQL 中组合 BM25 关键词检索、向量检索、RRF 混合排序与结构化过滤，自动管理检索 schema、索引与嵌入队列（processEmbeddings/EmbeddingWorker）。索引为普通 PG schema，依赖 pgvector/pg_textsearch/ltree 扩展，要求 PostgreSQL 18/19、Node≥22 或 Bun≥1.4。定位为纯检索机制库：不含用户/授权模型，不强加 RAG 框架或内容管道；另附可选 CLI（含 MCP 工具）与 Docker Compose 评估栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25、向量、RRF 混合检索及 JSONB/树/时间/正则组合过滤
- 索引驻留在用户自控的 PostgreSQL，无独立检索服务
- 内置嵌入队列与并发安全的后台 EmbeddingWorker
- 附可选 CLI 与 searchgres mcp stdio 工具

## 适用场景

- 为应用构建自有 Postgres 上的混合搜索
- 自建 RAG 检索层，自行控制分块与生成
- 在既有数据表上建立索引管道

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: searchgres.js is an open-source TypeScript library that combines BM25 keyword
> L68: searchgres.js owns the mechanics of retrieval, not your application architecture:
> L106: - RAG retrieval with your own chunking and generation stages;

## 星数曲线

```mermaid
xychart-beta
    title "timescale/searchgres-js 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-12", "2026-12-16", "2026-12-21"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 21]
```

2026-11-22 18 → 2026-12-21 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `711217531f4c` · [字段定义](../../DATASET.md)*
