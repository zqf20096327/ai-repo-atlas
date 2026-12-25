# MPCoreDeveloper/SharpCoreDB

⭐ 47 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MPCoreDeveloper/SharpCoreDB) · [官网](https://github.com/MPCoreDeveloper/SharpCoreDB) · 个人维护

**.NET 内嵌加密 SQL 数据库，支持单文件存储与服务器模式**

面向 .NET 11 / C# 15 的嵌入式 SQL 数据库：单文件 .scdb 存储、页级 AES-256-GCM 加密（托管代码实现，不依赖 SQLCipher 原生库）、ACID 事务与 WAL。SQL 表面兼容 SQLite，支持参数化查询、CTE、窗口函数、触发器等；同一引擎提供内嵌与服务器两种模式，可选 gRPC 与 PostgreSQL-wire 端点。向量索引、GraphRAG、分析等能力以独立可选包提供；基准测试工具与方法论随仓库发布，可自行复现。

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

- 单文件 .scdb 加密存储，AES-256-GCM 页级加密，无 SQLCipher 原生依赖
- 同一引擎支持内嵌与服务器模式，可选 gRPC 与 PostgreSQL-wire 端点
- SQLite 兼容 SQL 表面，含 CTE、窗口函数、触发器、向量索引
- 提供 ADO.NET、EF Core、linq2db、Dapper 等可选集成包

## 适用场景

- 需要静态加密数据且不希望携带平台原生加密库的 .NET 应用
- 同一数据文件需从内嵌部署平滑迁移到网络/服务器部署
- 在加密数据库内做向量检索与图分析

## 场景标签

 · 领域:数据库/存储

## 证据(README 行号)

> L5: SharpCoreDB is an embedded SQL database for .NET 11 / C# 15. It keeps an SQLite-like single-file workflow, protects 
> L19: - **Both embedded and server modes** on the same engine, with optional ADO.NET, EF Core, linq2db, Dapper, gRPC, and
> L85: |Analytics and search|`SharpCoreDB.Analytics`, `SharpCoreDB.Search`, `SharpCoreDB.VectorSearch`, `SharpCoreDB.Hybri

## 星数曲线

```mermaid
xychart-beta
    title "MPCoreDeveloper/SharpCoreDB 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-05", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 42 --> 48
    line [43, 44, 45, 46, 47, 47]
```

2026-11-26 43 → 2026-12-25 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bdf28f83ed22` · [字段定义](../../DATASET.md)*
