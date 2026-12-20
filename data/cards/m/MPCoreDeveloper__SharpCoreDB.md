# MPCoreDeveloper/SharpCoreDB

⭐ 46 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/MPCoreDeveloper/SharpCoreDB) · [官网](https://github.com/MPCoreDeveloper/SharpCoreDB) · 个人维护

**面向 .NET 团队的加密嵌入式数据库，含 gRPC 服务器与向量搜索**

SharpCoreDB 是运行于 .NET 11 的加密数据库，提供嵌入式引擎与 gRPC 服务器（HTTP/2 + HTTP/3）两种形态，数据以 AES-256-GCM 加密并具备 ACID 事务保证。功能包括向量搜索（HNSW 索引持久化）、分析与 GraphRAG/图算法、备份（逻辑复制/快照）、租户与授权机制。SQL 采用 SQLite 方言，兼容 EF Core 11 与 LINQ to DB，通过 NuGet 分发，另提供 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AES-256-GCM 加密与 ACID 事务的嵌入式存储
- gRPC (HTTP/2 + HTTP/3) 网络数据库服务器
- 内置向量搜索（HNSW 索引持久化）、分析与 GraphRAG/图算法
- 支持 EF Core 11、LINQ to DB、REST 与 ADO.NET 接入

## 适用场景

- 在 .NET 应用中嵌入加密本地数据库存储
- 通过 gRPC 提供网络数据库服务
- 在数据库内做向量搜索与 GraphRAG 查询

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L17: SharpCoreDB is for .NET teams that want **SQLite-like simplicity**, **enterprise-grade security**, and **server-sca
> L22: - Built-in **vector search**, **advanced analytics**, and **GraphRAG/graph algorithms**

## 星数曲线

```mermaid
xychart-beta
    title "MPCoreDeveloper/SharpCoreDB 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-05", "2026-12-16", "2026-12-20"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 46, 46]
```

2026-11-21 43 → 2026-12-20 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc02011ba14d` · [字段定义](../../DATASET.md)*
