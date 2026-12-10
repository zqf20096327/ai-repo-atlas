# paradedb/paradedb

⭐ 9,600 · Rust · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/paradedb/paradedb) · [官网](https://paradedb.com) · 组织维护

**为应用提供全文搜索、向量检索与聚合的 Postgres 扩展**

ParadeDB 以 Postgres 扩展形式提供，通过自定义索引在单一数据库内实现全文搜索、向量搜索与混合搜索，支持 BM25 评分、高亮、分词器、过滤、分面、聚合（含列式存储）及 JOIN，保持标准 SQL 与 ACID 事务。底层集成 Tantivy（搜索）与 Apache DataFusion（OLAP 处理）。本地可通过 Docker 脚本运行，另有云托管与自托管部署选项，并提供 ORM 集成与 AI Agent 相关集成（Agent Skills、MCP、Cursor 插件）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pg_search 扩展在 Postgres 内提供全文与向量搜索
- BM25 评分、高亮、分词器与分面过滤
- 混合搜索与列式存储聚合
- 提供 MCP 集成与 Cursor 插件等 AI Agent 接入方式

## 适用场景

- 在 Postgres 中为应用数据添加全文搜索
- 对同一库内的向量与应用数据做混合检索
- 用 SQL 做带 BM25 评分与聚合的分析查询

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L33: ParadeDB upgrades Postgres with a custom index for fast full-text and vector search, BM25 scoring, filters, facets,
> L74: ### AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "paradedb/paradedb 星数(近 23 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 9496 --> 9609
    line [9505, 9508, 9511, 9514, 9530, 9537, 9540, 9543, 9550, 9554, 9555, 9559, 9568, 9572, 9573, 9571, 9573, 9579, 9584, 9591, 9593, 9594, 9600]
```

2026-11-11 9,505 → 2026-12-10 9,600（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `407eb390fc02` · [字段定义](../../DATASET.md)*
