# igor-suhorukov/pg_vexec

⭐ 18 · C · 推送 2027-01-01 · [GitHub](https://github.com/igor-suhorukov/pg_vexec) · [官网](https://igor-suhorukov.github.io/blog/2026/10/07/vectorized-postgresql-extension/) · 个人维护

**为 PostgreSQL 19 提供向量化查询执行的分析加速扩展**

以扩展形式为 PostgreSQL 19 增加向量化（按批处理行）的执行器与代价模型查询路径，通过预加载与 `vexec.mode` 配置按连接启用，无需分叉内核；普通表扫描、连接与聚合在批处理下运行，另提供 Parquet/Iceberg/lakeFS 数据湖读取、pgvector 近邻搜索、HDBSCAN/K-means 聚类、scikit-learn 批量推理与 SPARQL 知识图谱查询等实验模块，AI assistant 可经 MCP 以只读角色访问报告。标注实验性功能包括 ASOF join、聚类与批推理函数。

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

- 向量化扫描、连接与聚合，通过 shared_preload_libraries 启用，保留既有 SQL 与 BI 工具
- 读取 S3 上的 Parquet 文件、Iceberg 表与 lakeFS 导出，可经 Lakekeeper REST 目录与临时凭证访问
- 模块覆盖 pgvector 语义搜索、HDBSCAN/K-means 聚类、scikit-learn 推理、PostGIS/MobilityDB、SPARQL 图查询
- 提供五种 Docker 镜像标签（base/parquet/full/mobilitydb/ml），支持 AMD64 与 ARM64

## 适用场景

- 在不改动 SQL 与 BI 工具的前提下加速报表类分析查询
- 直接查询 S3 上 Parquet/Iceberg 存档数据并与在线表连接
- 在 SQL 中对客户/评论向量做搜索、聚类与分群
- 通过 MCP 让 AI agent 以只读方式查询已批准的报表数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: pg_vexec is an open-source extension that adds vectorized execution
> L99: - **Prioritize customers for follow-up.** Apply a trained churn model to
> L118: - **Give an agent access to approved reports.** Connect an AI assistant

## 星数曲线

```mermaid
xychart-beta
    title "igor-suhorukov/pg_vexec 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-21 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `13fea0da772b` · [字段定义](../../DATASET.md)*
