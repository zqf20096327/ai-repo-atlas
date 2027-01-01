# rustic-ai/uni-db

⭐ 63 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rustic-ai/uni-db) · [官网](https://rustic-ai.github.io/uni-db/) · 组织维护

**嵌入式多模态数据库：属性图+向量检索+列式存储一体**

以库形式嵌入应用运行的数据库引擎，合并三类存储：OpenCypher 属性图查询（MATCH/CREATE/WHERE 等）、K-NN 向量检索（L2/余弦、预过滤与 BM25 混合融合）、Lance 列式持久化（本地磁盘或 S3/GCS 对象存储）。默认开启快照隔离与乐观并发控制的可串行化事务，内置 PageRank、Louvain 等图算法库，支持 Datalog 风格递归规则推理，并提供命名图分支（嵌套、TTL、结构 diff）。提供 Rust crate 与 PyO3 Python 绑定及同步/异步 API，另有 uni-pydantic OGM 包。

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

- 嵌入式 serverless：作为库运行，无服务进程
- OpenCypher 属性图查询 + 向量/BM25 混合检索
- Lance 列式存储，支持本地与 S3/GCS 对象存储
- Rust crate 与 Python 绑定（PyO3），含同步/异步 API

## 适用场景

- 为本地应用提供图、向量、列式统一的数据访问层
- 构建 RAG 类应用所需的向量检索与知识图谱
- 基于对象存储实现数据的持久化与分支管理

## 场景标签

`知识图谱` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: **Uni** is an embedded database that combines a property graph (OpenCypher), vector search, and columnar storage (La
> L13: - **Embedded & Serverless:** Runs as a library within your application — no server process.
> L17: - **Vector Search:** K-NN similarity search (L2, cosine) with pre-filter and threshold support, plus hybrid vector 

## 星数曲线

```mermaid
xychart-beta
    title "rustic-ai/uni-db 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 60 --> 64
    line [61, 63, 63]
```

2026-12-02 61 → 2027-01-01 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `3e817e860d69` · [字段定义](../../DATASET.md)*
