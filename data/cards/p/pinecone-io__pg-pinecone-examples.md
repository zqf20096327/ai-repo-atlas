# pinecone-io/pg-pinecone-examples

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/pinecone-io/pg-pinecone-examples) · [官网](https://pinecone.io) · 组织维护

**pg_pinecone Postgres 扩展的示例应用合集**

Pinecone 官方的 pg_pinecone 扩展示例仓库：每个文件夹是一个自包含示例应用，含独立 README、Docker Compose 文件与 Python 工程，可单独克隆运行。当前提供 filtered-search-with-pg-pinecone 示例，演示在 50 万余条大都会博物馆数据上对 pgvector HNSW 搜索加 WHERE 过滤，并给出 pg_pinecone 与 pgvector 在过滤场景下的返回结果差异。许可证为 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自包含示例应用：独立 README + Docker Compose + Python 工程
- 演示 pgvector HNSW 搜索的 WHERE 过滤用法
- 基于 503,480 条 Met Museum 对象数据

## 适用场景

- 克隆仓库运行示例，学习 pg_pinecone 混合检索
- 为 Postgres 过滤向量搜索寻找可复用实现方案

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Sample apps for pg_pinecone, a Postgres extension from Pinecone. Each folder is a self-contained app with its own RE
> L9: |filtered-search-with-pg-pinecone|Add a `WHERE` filter to a pgvector HNSW search over 503,480 Met Museum objects and

## 星数曲线

```mermaid
xychart-beta
    title "pinecone-io/pg-pinecone-examples 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d1eec49694bc` · [字段定义](../../DATASET.md)*
