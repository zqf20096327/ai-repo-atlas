# MPCoreDeveloper/SharpCoreDB

⭐ 47 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MPCoreDeveloper/SharpCoreDB) · [官网](https://github.com/MPCoreDeveloper/SharpCoreDB) · 个人维护

**.NET 单文件加密 SQL 数据库，含向量检索与 GraphRAG**

面向 .NET 11/C# 15 的嵌入式 SQL 数据库，保持 SQLite 式单文件（.scdb）工作流，以纯托管代码实现页级 AES-256-GCM 加密，无需 SQLCipher 原生二进制。提供 SQLite 兼容 SQL 面（CTE、窗口函数、触发器等）、ACID/WAL，并可在同一引擎上切换嵌入与服务器模式（gRPC、PostgreSQL-wire 端点、TLS、RBAC）。可选扩展包覆盖 ADO.NET/EF Core/Dapper 接入、向量检索（FLAT/HNSW/DiskANN）、BM25 混合检索、GraphRAG 与分析。写事务按数据库串行化，README 明示不适合高并发写场景。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 .scdb 加密存储，托管代码实现 AES-256-GCM，无原生 SQLCipher 依赖
- 同一文件内提供 FLAT/HNSW/DiskANN 向量索引、BM25 秩融合混合检索与 GraphRAG
- 嵌入与服务器双模式，支持 gRPC 与 PostgreSQL-wire 端点
- 可调 SQL 方言 profile：Native、SQLite strict、PostgreSQL、T-SQL

## 适用场景

- 需要单文件加密数据库且不想分发 SQLCipher 原生库的 .NET 应用
- 从单机嵌入逐步扩展到多服务共享的数据库服务器部署
- 在同一加密文件内实现向量检索、关键词检索与 GraphRAG
- 需要 SQLite 兼容 SQL 语法并迁移到 PostgreSQL/T-SQL 方言的项目

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: SharpCoreDB is an embedded SQL database for .NET 11 / C# 15. It keeps an SQLite-like single-file workflow, protects 
> L81: Embeddings, vector search, keyword search and GraphRAG do not have to mean a second database. The same encrypted `.

## 星数曲线

```mermaid
xychart-beta
    title "MPCoreDeveloper/SharpCoreDB 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-16", "2026-12-24", "2026-12-28"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-11-29 44 → 2026-12-28 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6259dfe36179` · [字段定义](../../DATASET.md)*
