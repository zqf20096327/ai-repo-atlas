# chroy66/pgvector

⭐ 681 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/chroy66/pgvector) · [官网](https://chroy66.github.io/pgvector/) · 个人维护

**面向 Windows 用户的 pgvector 向量检索参考文档页**

本仓库是 pgvector（Postgres 向量相似度检索扩展）的参考文档页，面向 Windows 10/11 与 Linux 环境。内容以问答叙事形式覆盖典型工作流：CREATE EXTENSION 启用扩展、vector(1536) 列定义、HNSW 与 IVFFlat 索引的选择与调参（lists、m、ef_construction、hnsw.ef_search）、用 EXPLAIN ANALYZE 观测延迟，以及交付时的 pg_dump --schema-only 与迁移注意事项。附一键访问的在线参考页面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 HNSW/IVFFlat 索引选型与参数调优流程
- 说明 CREATE EXTENSION vector 与 vector(1536) 列定义步骤
- 以问答叙事呈现 embedding 入库、召回检查、延迟调优的日常流程
- 附 hnsw.ef_search 固定与模型名记录等实践建议

## 适用场景

- 在 Windows 工作站上安装和使用 pgvector 做文档语义检索
- 为文档搜索产品调优向量索引的召回率与查询延迟
- 了解 HNSW 与 IVFFlat 索引的选型与迁移写法

## 场景标签

`向量数据库` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L5:  Pgvector, vector similarity search, Postgres embeddings, Windows database extension, semantic search
> L25: Most mornings start with checking recall on a fresh embedding batch. The user runs a few nearest neighbor queries t
> L31: Enable the extension with `CREATE EXTENSION vector;`, then define the column as `vector(1536)` before any data land

## 星数曲线

```mermaid
xychart-beta
    title "chroy66/pgvector 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 632
    line [47, 183, 257, 370, 439, 496, 574, 579, 579]
```

2026-12-24 47 → 2027-01-02 579（+532）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `102287383a8f` · [字段定义](../../DATASET.md)*
