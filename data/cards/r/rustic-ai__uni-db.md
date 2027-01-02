# rustic-ai/uni-db

⭐ 63 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rustic-ai/uni-db) · [官网](https://rustic-ai.github.io/uni-db/) · 组织维护

**嵌入式多模态数据库：属性图+向量搜索+列式存储单引擎**

以库形式嵌入应用的数据库引擎，将 OpenCypher 属性图、K-NN 向量搜索与 Lance 列式存储合并为单一引擎，可持久化到本地磁盘或 S3/GCS/Azure 对象存储。默认启用快照隔离与乐观并发控制的事务；支持 Datalog 风格递归规则（含概率语义与神经谓词）、PageRank/Louvain 等图算法、可命名分支与结构化 diff。提供 Rust crate 与 PyO3 Python 绑定及 uni-pydantic OGM；Rust 需 1.97+，Python 需 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 库形态嵌入应用运行，无需服务器进程
- OpenCypher 属性图查询与 K-NN 向量搜索（含混合 BM25 融合）
- Lance 列式存储，支持 S3/GCS/Azure 对象存储持久化
- Rust 原生 crate 与 PyO3 Python 绑定，另有 uni-pydantic OGM

## 适用场景

- 在应用内嵌图与向量数据，不部署独立数据库服务
- 为 agent 或知识管理场景提供图+向量混合存储
- 以 S3/GCS 为后端实现本地快速访问与持久 durability

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: **Uni** is an embedded database that combines a property graph (OpenCypher), vector search, and columnar storage (La
> L13: - **Embedded & Serverless:** Runs as a library within your application — no server process.
> L16: - **Locy Reasoning:** Datalog-style recursive rules over the graph, with probabilistic semantics and neural predica

## 星数曲线

```mermaid
xychart-beta
    title "rustic-ai/uni-db 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 60 --> 64
    line [61, 63, 63]
```

2026-12-03 61 → 2027-01-02 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8b99a5a096de` · [字段定义](../../DATASET.md)*
