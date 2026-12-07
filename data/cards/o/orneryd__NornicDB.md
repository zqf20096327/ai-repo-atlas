# orneryd/NornicDB

⭐ 936 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/orneryd/NornicDB) · 个人维护

**兼容 Neo4j 的图+向量+时序数据库，面向 AI 应用**

NornicDB 是一个分布式图数据库，将 Cypher 查询、图遍历、向量搜索（子毫秒 HNSW）与 MVCC 历史读取结合在同一存储中。通过 Neo4j Bolt/Cypher 与 qdrant gRPC 协议兼容，声称可无缝替换。提供 schema、托管 embedding、重排序与 LLM 集成、GPU 加速等面向 AI 应用的功能。以 Go 编写，可嵌入 Go 应用；通过 Docker、Homebrew、macOS 安装包或源码构建分发，管理 UI 运行在 7474 端口。新持久化存储需外部配置加密密码或 KMS 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图+向量+MVCC 历史读取一体化存储，HNSW 搜索亚毫秒延迟
- 兼容 Neo4j Bolt/Cypher 与 qdrant gRPC，可切换不改代码
- 多架构 GPU 支持：CUDA、Metal、Vulkan
- 提供托管 embedding、重排序与 agent 集成能力

## 适用场景

- 为 GraphRAG / agent 记忆场景提供图+向量检索后端
- 从 Neo4j 或 qdrant 迁移而无需改查询代码
- 需要查询历史状态版本的应用数据建模
- 嵌入 Go 应用作为本地数据库运行

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L71: NornicDB is a graph database that combines Cypher queries, graph traversal, vector search, and historical reads. It
> L76: - Combine graph traversal with vector and full-text retrieval.
> L89: - Vector search, memory policies, and agent integration.

## 星数曲线

```mermaid
xychart-beta
    title "orneryd/NornicDB 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07"]
    y-axis "stars" 914 --> 940
    line [916, 924, 928, 930, 931, 932, 933, 935, 936, 935, 936, 938, 937, 936, 936]
```

2026-11-07 916 → 2026-12-07 936（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `48a60a054eaa` · [字段定义](../../DATASET.md)*
