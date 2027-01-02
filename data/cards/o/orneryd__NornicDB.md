# orneryd/NornicDB

⭐ 953 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/orneryd/NornicDB) · 个人维护

**兼容 Neo4j 的图+向量+时序历史数据库，面向 AI 应用**

用 Go 编写的分布式图数据库，在同一存储中结合 Cypher 查询、图遍历、向量搜索（HNSW）与基于 MVCC 的历史读取，支持 Bolt 与 HTTP 接口，并可嵌入 Go 应用。宣称兼容 Neo4j Bolt/Cypher 与 Qdrant gRPC，提供托管嵌入、重排序、schema 与时间约束等功能。通过 Docker、Homebrew、macOS 安装包或源码构建部署，支持 CPU 与 CUDA/Metal/Vulkan GPU 加速，静态数据加密需通过环境变量显式开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图遍历 + 向量搜索 + 全文检索的混合查询
- MVCC 历史读取与事务、持久化
- Neo4j Bolt/Cypher 兼容与迁移支持，可嵌入 Go 应用
- CPU/CUDA/Metal/Vulkan 多架构加速与 MCP server/Agent 集成

## 适用场景

- 为 AI Agent 提供图+向量混合的记忆存储
- 从 Neo4j 迁移并保留 Cypher 查询兼容
- 需要按时间点读取历史状态的图数据应用
- 本地部署支持向量检索的图数据库

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L71: NornicDB is a graph database that combines Cypher queries, graph traversal, vector search, and historical reads. It
> L89: - Vector search, memory policies, and agent integration.

## 星数曲线

```mermaid
xychart-beta
    title "orneryd/NornicDB 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 935 --> 954
    line [937, 936, 937, 938, 940, 944, 945, 946, 948, 949, 948, 949, 951, 952, 953, 953]
```

2026-12-03 937 → 2027-01-02 953（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `370a3a6a7132` · [字段定义](../../DATASET.md)*
