# msoedov/vector_lake

⭐ 61 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/msoedov/vector_lake) · 个人维护

**基于 S3 的向量数据库库，服务 LLM Agent 与 RAG**

VectorLake 是以 S3 为存储后端的向量数据库 Python 包，提供高维向量的存储与近似最近邻查询：默认以随机超平面 LSH 将向量路由到分片，查询时多探针探测分片并在分片内做精确余弦相似度检索，大分片可用 use_hnsw=True 切换 HNSW。支持磁盘、网络卷与 S3 持久化、自定义数据分区策略、元数据过滤与按条件删除更新，面向需要在 S3 上低成本存储和检索嵌入数据的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- random-hyperplane LSH 分片路由 + multi-probe 查询，可选 HNSW 近似检索
- 数据可持久化到磁盘、网络卷与 S3
- 自定义分区策略与元数据过滤（精确匹配与 lambda 表达式）
- 提供 LangChain Retrieval 与 Agno Knowledge 集成

## 适用场景

- 在 S3 上存储与检索机器学习项目的嵌入向量
- 为 LLM Agent 搭建向量检索后端
- 配合 LangChain 做文档检索（RAG）
- 为实验数据提供 feature store

## 场景标签

`向量数据库` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: VectorLake is a robust, vector database designed for low maintenance, cost, efficient storage and ANN querying of an
> L108: VectorLake routes vectors to shards with random-hyperplane LSH, so similar vectors land in the same shard. A query

## 星数曲线

```mermaid
xychart-beta
    title "msoedov/vector_lake 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-20", "2026-12-25"]
    y-axis "stars" 58 --> 62
    line [59, 61, 61]
```

2026-11-26 59 → 2026-12-25 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bda484bcbec6` · [字段定义](../../DATASET.md)*
