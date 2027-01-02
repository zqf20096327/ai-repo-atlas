# ToucanDB/ToucanDB

⭐ 16 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ToucanDB/ToucanDB) · [官网](https://PierreHenry.Dev) · 个人维护

**本地嵌入型向量数据库引擎，服务 RAG 与语义检索开发者**

以 Python 库形式嵌入应用的向量数据库，用 SQLite 做持久化、FAISS 做向量检索，无需独立数据库服务器。支持余弦/点积/欧氏相似度、flat 精确检索与 HNSW/IVF 近似索引、原子批量写入、崩溃后索引重建、可选加密和 LRU 缓存预算。内置无依赖的 RAG 管道（分块、命名空间隔离、来源归因、注入生成器），提供 Sentence Transformers 与 OpenAI 的懒加载嵌入适配器。限制：单进程拥有数据库目录，非分布式，不自带 HTTP/认证/多租户，当前为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SQLite 持久化 + FAISS 检索，单进程嵌入运行，无需后端服务器
- flat/HNSW/IVF 三种索引与三种相似度度量
- 崩溃后按 generation 检查确定性重建索引快照
- 核心包内置零依赖 RAG 管道，含来源归因与检索评估

## 适用场景

- 为桌面工具或本地 agent 加语义检索与应用记忆
- 搭建私有化 RAG 应用，数据不出本机
- 在自有应用进程内嵌向量检索，避免部署独立数据库服务
- 对嵌入检索做 recall/MRR 评估与管道追踪

## 场景标签

`向量数据库` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **Store, index, and search high-dimensional vector embeddings. Built for RAG systems, semantic search, and LLM appli
> L9: An embedded, local-first vector database for semantic search, RAG, and
> L30: - A dependency-free RAG pipeline with chunking, namespace isolation, pruning,

## 星数曲线

```mermaid
xychart-beta
    title "ToucanDB/ToucanDB 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6b084ccc9ab4` · [字段定义](../../DATASET.md)*
