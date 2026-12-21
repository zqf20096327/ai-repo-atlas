# MPCoreDeveloper/SharpCoreDB

⭐ 46 · C# · MIT · 推送 2026-12-20 · [GitHub](https://github.com/MPCoreDeveloper/SharpCoreDB) · [官网](https://github.com/MPCoreDeveloper/SharpCoreDB) · 个人维护

**面向 .NET 团队的嵌入式加密数据库，含 gRPC 服务器模式**

为 .NET 开发者提供的 MIT 许可数据库引擎，可在嵌入式模式（类 SQLite 的单文件使用方式）与 gRPC 服务器模式（HTTP/2 + HTTP/3）下运行。提供 AES-256-GCM 加密、ACID 事务、向量搜索（HNSW 索引持久化）、分析查询、图算法与 GraphRAG 能力，SQL 方言采用 SQLite 风格并支持 EF Core、LINQ to DB、ADO.NET、REST 接入。要求 .NET 11 运行时；发布说明集中于版本历史、缺陷修复与测试套件数据，安装与使用细节在可见范围外。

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

- 嵌入式引擎与 gRPC 服务器两种运行形态
- AES-256-GCM 加密与 ACID 事务保证
- 内置向量搜索、图算法与 GraphRAG 能力
- 通过 gRPC、REST、ADO.NET、EF Core 等多接口访问

## 适用场景

- 为 .NET 应用嵌入带加密的本地数据库
- 通过 gRPC 部署为网络数据库服务
- 在数据库内做向量搜索与图算法分析

## 场景标签

`数据分析` `RAG` `向量数据库` · 领域:效率与自动化

## 证据(README 行号)

> L17: SharpCoreDB is for .NET teams that want **SQLite-like simplicity**, **enterprise-grade security**, and **server-sca
> L22: - Built-in **vector search**, **advanced analytics**, and **GraphRAG/graph algorithms**
> L21: - A secure network database via **gRPC (HTTP/2 + HTTP/3)**

## 星数曲线

```mermaid
xychart-beta
    title "MPCoreDeveloper/SharpCoreDB 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-05", "2026-12-16", "2026-12-21"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 46, 46]
```

2026-11-22 43 → 2026-12-21 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `ca6d15fd217c` · [字段定义](../../DATASET.md)*
