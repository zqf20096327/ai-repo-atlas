# MPCoreDeveloper/SharpCoreDB

⭐ 47 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MPCoreDeveloper/SharpCoreDB) · [官网](https://github.com/MPCoreDeveloper/SharpCoreDB) · 个人维护

**面向 .NET 开发者的加密单文件 SQL 数据库**

面向 .NET 11/C# 15 的嵌入式 SQL 数据库：单文件（.scdb）存储，页级 AES-256-GCM 加密全部由托管代码实现，无需 SQLCipher 原生二进制；SQL 接口兼容 SQLite，支持 ACID、WAL、CTE、窗口函数等，并可通过附加包启用 ADO.NET/EF Core/Dapper、gRPC 与 PostgreSQL-wire 服务端模式（写操作按库串行化）。检索部分提供 FLAT/HNSW/DiskANN 向量索引、BM25 混合检索与 GraphRAG 扩展。通过 NuGet 分发，MIT 许可。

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

- 托管代码实现页级 AES-256-GCM 加密的单文件数据库
- 嵌入式与 gRPC/PostgreSQL-wire 服务端模式共用同一引擎
- 三种向量索引（FLAT/HNSW/DiskANN Vamana）与 BM25 秩融合混合检索
- SQLite 兼容 SQL 及可调方言（PostgreSQL、T-SQL）

## 适用场景

- 为 .NET 应用提供加密的嵌入式本地存储
- 应用跨进程后迁移到带 TLS/RBAC 的服务端模式
- 在同一加密文件内做向量检索与 GraphRAG

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: SharpCoreDB is an embedded SQL database for .NET 11 / C# 15. It keeps an SQLite-like single-file workflow, protects 
> L79: ## AI-ready search, in the same file
> L81: Embeddings, vector search, keyword search and GraphRAG do not have to mean a second database. The same encrypted `.

## 星数曲线

```mermaid
xychart-beta
    title "MPCoreDeveloper/SharpCoreDB 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-16", "2026-12-24", "2027-01-01"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-12-02 44 → 2027-01-01 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9180818b8ff6` · [字段定义](../../DATASET.md)*
