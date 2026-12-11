# paradedb/paradedb

⭐ 9,600 · Rust · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/paradedb/paradedb) · [官网](https://paradedb.com) · 组织维护

**面向应用数据、全文搜索、向量检索与分析的一体化 Postgres 扩展**

ParadeDB 以 Postgres 扩展形式提供，通过自定义索引为 Postgres 增加全文搜索与向量检索能力，支持 BM25 评分、分词过滤、高亮、过滤向量搜索、混合搜索、聚合与 JOIN，应用数据与搜索引擎共存于单一数据库并保留 SQL 与 ACID 事务。底层集成 Rust 生态库 Tantivy（搜索）与 Apache DataFusion（OLAP），通过 pgrx 桥接。提供 Docker 本地运行脚本，另有托管云与自托管部署选项，采用 AGPLv3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pg_search 扩展提供 BM25 全文搜索与向量搜索
- 支持混合搜索、过滤、聚合、列式存储与 JOIN
- 基于 Tantivy 与 Apache DataFusion 的 Rust 依赖栈
- 与多种 ORM/框架及 PaaS 平台集成

## 适用场景

- 为应用在同一 Postgres 中叠加全文与向量搜索
- 构建需要 BM25 与向量混合检索的检索服务
- 在 Postgres 上做聚合分析与 HTAP 负载

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L8:  One Postgres for your application data, full-text search, vector retrieval, and aggregations.
> L33: ParadeDB upgrades Postgres with a custom index for fast full-text and vector search, BM25 scoring, filters, facets,
> L40: - [x] Vector Search

## 星数曲线

```mermaid
xychart-beta
    title "paradedb/paradedb 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9499 --> 9609
    line [9508, 9511, 9514, 9530, 9537, 9540, 9543, 9550, 9554, 9555, 9559, 9568, 9572, 9573, 9571, 9573, 9579, 9584, 9591, 9593, 9594, 9600, 9600]
```

2026-11-12 9,508 → 2026-12-11 9,600（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2628927f6cc8` · [字段定义](../../DATASET.md)*
