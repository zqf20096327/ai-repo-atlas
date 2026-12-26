# MPCoreDeveloper/SharpCoreDB

⭐ 47 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/MPCoreDeveloper/SharpCoreDB) · [官网](https://github.com/MPCoreDeveloper/SharpCoreDB) · 个人维护

**面向 .NET 开发者的单文件 AES-256-GCM 加密嵌入式数据库**

面向 .NET 11/C# 15 的嵌入式 SQL 数据库，以单文件（.scdb）承载 SQLite 风格的使用流程，在托管代码中实现页级 AES-256-GCM 加密，免去 SQLCipher 原生二进制依赖。支持嵌入式与服务器双模式：服务器模式经 gRPC 与 PostgreSQL-wire 端点供多进程访问，带 TLS、RBAC、租户、备份与指标；每个数据库写操作串行化，README 明确其不适用于高并发写场景。核心包聚焦存储与 SQL，数据分析、向量检索、GraphRAG 等以可选 NuGet 包提供。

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

- 单文件 .scdb 存储，页级 AES-256-GCM 加密，ACID 事务与 WAL
- SQLite 兼容 SQL 表面：CTE、窗口函数、触发器、RETURNING、ON CONFLICT
- 嵌入式与服务器双模式，提供 ADO.NET/EF Core/Dapper/gRPC/PostgreSQL-wire 端点
- 可选扩展包覆盖向量检索、混合搜索、图与 GraphRAG、CQRS/事件溯源

## 适用场景

- 为 .NET 应用提供开箱即用的静态加密数据库
- 应用跨进程扩展时切换到服务器模式而不改数据模型
- 基于向量/图扩展包做检索与 GraphRAG 场景

## 场景标签

`向量数据库` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: SharpCoreDB is an embedded SQL database for .NET 11 / C# 15. It keeps an SQLite-like single-file workflow, protects 
> L19: - **Both embedded and server modes** on the same engine, with optional ADO.NET, EF Core, linq2db, Dapper, gRPC, and
> L87: |Analytics and search|`SharpCoreDB.Analytics`, `SharpCoreDB.Search`, `SharpCoreDB.VectorSearch`, `SharpCoreDB.Hybri
> L88: |Graph and GraphRAG|`SharpCoreDB.Graph`, `SharpCoreDB.Graph.Advanced`|

## 星数曲线

```mermaid
xychart-beta
    title "MPCoreDeveloper/SharpCoreDB 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 42 --> 48
    line [43, 44, 45, 46, 47, 47]
```

2026-11-27 43 → 2026-12-26 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `058cf1ecb7d4` · [字段定义](../../DATASET.md)*
