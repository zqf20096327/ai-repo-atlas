# igor-suhorukov/pg_vexec

⭐ 16 · C · 推送 2026-12-22 · [GitHub](https://github.com/igor-suhorukov/pg_vexec) · [官网](https://igor-suhorukov.github.io/blog/2026/10/07/vectorized-postgresql-extension/) · 个人维护

**PostgreSQL 19 向量化查询执行扩展，加速 OLAP 分析**

以 PostgreSQL 钩子扩展形式实现的向量化查询计划器与执行器，无需 fork PostgreSQL，按批次处理行以加速既有表上的分析 SQL，SQL 与驱动保持不变。通过 vexec.mode 在 auto/off 间切换，EXPLAIN 可查看 Vec Seq Scan/Vec Aggregate 批处理步骤。可选镜像变体加入 Parquet/Iceberg/Lance 读取、向量聚类、SPARQL 知识图谱、PL/Python 机器学习评分及 PostGIS/MobilityDB 支持。提供 Docker 镜像（AMD64/ARM64）安装。README 主体为基准测试数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 PostgreSQL 钩子的扩展实现，无需 fork
- 支持 Parquet、Iceberg、Lance 数据源的湖仓分析
- vexec_parquet/vexec_cluster/pg_knowledge_base 等可选扩展
- 提供五种 Docker 镜像变体（base/parquet/full/mobilitydb/ml）

## 适用场景

- 在现有 PostgreSQL 表上跑报表与看板分析查询
- SQL 直接 join S3 上的 Parquet/Iceberg 数据
- 用 PostGIS/MobilityDB 加速空间与轨迹分析
- 把 RDF 知识图谱查询结果与 SQL 表关联

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: pg_vexec speeds up analytical SQL on standard PostgreSQL by processing rows
> L8: and Lance, cluster embeddings, and query an RDF knowledge graph from SQL.
> L35: - **AI agents.** Give an agent [a count and an example for each recurring

## 星数曲线

```mermaid
xychart-beta
    title "igor-suhorukov/pg_vexec 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-21 15 → 2026-12-25 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5b737b98f8df` · [字段定义](../../DATASET.md)*
