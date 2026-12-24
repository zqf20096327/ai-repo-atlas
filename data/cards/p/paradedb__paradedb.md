# paradedb/paradedb

⭐ 9,637 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/paradedb/paradedb) · [官网](https://paradedb.com) · 组织维护

**让 Postgres 一个库同时承担应用数据、全文搜索与向量检索**

以 Postgres 扩展（pg_search）形式提供的数据库增强方案：通过自定义索引在库内实现全文搜索、BM25 评分、高亮、分词、向量检索（含过滤向量搜索、距离度量、量化、pgvector 兼容）、混合搜索、聚合（列式存储、facets）与 JOIN，保持标准 SQL 与 ACID 事务。底层集成 Rust 生态的 Tantivy（搜索）与 Apache DataFusion（OLAP），通过 pgrx 桥接。提供 Docker 本地运行脚本、云端托管与自托管部署，采用 AGPLv3 许可并有商业授权通道。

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

- 以 Postgres 扩展形式提供 BM25 全文搜索与向量检索
- 混合搜索与过滤向量搜索，兼容 pgvector
- 聚合能力含列式存储、bucket/metrics 与 facets
- 集成 Tantivy 与 Apache DataFusion 实现 OLAP 处理

## 适用场景

- 用单个 Postgres 替代独立搜索引擎维护应用数据与检索
- 在库内实现全文+向量混合搜索
- 对结构化数据做带 facets 的聚合分析
- 通过 ORM（Prisma/Django/SQLAlchemy 等）接入现有项目

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L8:  One Postgres for your application data, full-text search, vector retrieval, and aggregations.
> L33: ParadeDB upgrades Postgres with a custom index for fast full-text and vector search, BM25 scoring, filters, facets,

## 星数曲线

```mermaid
xychart-beta
    title "paradedb/paradedb 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9552 --> 9639
    line [9559, 9568, 9572, 9573, 9571, 9573, 9579, 9584, 9591, 9593, 9594, 9600, 9602, 9604, 9606, 9612, 9617, 9620, 9622, 9624, 9622, 9628, 9631, 9632]
```

2026-11-25 9,559 → 2026-12-24 9,632（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6bd6d264bd34` · [字段定义](../../DATASET.md)*
