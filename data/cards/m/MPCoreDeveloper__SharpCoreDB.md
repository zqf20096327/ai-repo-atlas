# MPCoreDeveloper/SharpCoreDB

⭐ 46 · C# · MIT · 推送 2026-12-18 · [GitHub](https://github.com/MPCoreDeveloper/SharpCoreDB) · [官网](https://github.com/MPCoreDeveloper/SharpCoreDB) · 个人维护

**面向 .NET 团队的加密嵌入式数据库，含 gRPC 服务器**

SharpCoreDB 是一个面向 .NET 团队的加密数据库：以类似 SQLite 的使用方式提供嵌入式存储引擎（AES-256-GCM 加密、ACID 事务、SQL 方言），同时提供 gRPC/REST 服务器模式与 ADO.NET 客户端。内置向量搜索（HNSW 索引）、图算法、GraphRAG 与分析能力。README 主体为 v2.3.13 及各历史版本的发布说明，列出安全公告修复、SQLite 兼容性扩展（标量函数、子查询、集合操作、PostgreSQL 事务兼容）与测试规模；安装方式为 NuGet 包与 Docker 镜像，运行需 .NET 11。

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

- 嵌入式引擎 + gRPC（HTTP/2 与 HTTP/3）服务器两种使用形态
- AES-256-GCM 加密与 ACID 事务，文件格式为自有 .scdb
- 内置向量搜索（HNSW 索引持久化）、GraphRAG 与图算法
- SQL 方言与 SQLite 兼容，另支持 EF Core、linq2DB、Dapper 等客户端框架

## 适用场景

- 为 .NET 应用提供本地加密的嵌入式存储
- 通过 gRPC/REST 将数据库作为网络服务运行
- 在数据库内做向量搜索与 GraphRAG 类查询
- 需要备份、密码轮换与多租户授权的数据库管理场景

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: **High-Performance Encrypted Database for .NET 11**
> L6: **Embedded engine + production gRPC server in one ecosystem**
> L17: SharpCoreDB is for .NET teams that want **SQLite-like simplicity**, **enterprise-grade security**, and **server-sca
> L22: - Built-in **vector search**, **advanced analytics**, and **GraphRAG/graph algorithms**

## 星数曲线

```mermaid
xychart-beta
    title "MPCoreDeveloper/SharpCoreDB 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-12-05", "2026-12-16", "2026-12-18"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 46, 46]
```

2026-11-19 43 → 2026-12-18 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ee95eee6b149` · [字段定义](../../DATASET.md)*
