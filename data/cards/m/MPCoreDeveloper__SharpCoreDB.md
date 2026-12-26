# MPCoreDeveloper/SharpCoreDB

⭐ 47 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/MPCoreDeveloper/SharpCoreDB) · [官网](https://github.com/MPCoreDeveloper/SharpCoreDB) · 个人维护

**为 .NET 开发者提供加密单文件嵌入式 SQL 数据库**

面向 .NET 11 的嵌入式单文件 SQL 数据库（.scdb），以托管代码实现页级 AES-256-GCM 加密，无需平台相关的 SQLCipher 原生二进制。支持 ACID 事务、WAL、CTE、窗口函数、触发器、向量索引等 SQL 能力，可调 SQLite/PostgreSQL/T-SQL 方言档位；同一引擎提供嵌入与服务器两种模式，服务器模式带 TLS、RBAC、租户、备份与指标，写入按库串行化。核心包之外以可选 NuGet 包提供 EF Core、Dapper、gRPC、向量检索、图与 GraphRAG、CQRS 等扩展。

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

- 单文件 .scdb 存储，页级 AES-256-GCM 托管加密，ACID 事务与 WAL
- SQLite 兼容 SQL 表面，可调 Native/SQLite/PostgreSQL/T-SQL 方言档位
- 同一引擎支持嵌入模式与服务器模式（TLS/RBAC/租户/gRPC/PostgreSQL wire）
- 可选扩展包：EF Core、向量检索、图与 GraphRAG、Analytics、CQRS

## 适用场景

- 在 .NET 应用中嵌入带静态加密的单文件数据库
- 应用超出单进程后平滑迁移到服务器模式部署
- 在数据库内做向量检索与 GraphRAG 查询
- 需要 PostgreSQL wire 协议接入的客户端场景

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: **Encrypted, single-file SQL database for .NET — AES-256-GCM at rest, without native SQLCipher binaries.**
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `dba5c0750c78` · [字段定义](../../DATASET.md)*
