# MPCoreDeveloper/SharpCoreDB

⭐ 46 · C# · MIT · 推送 2026-12-17 · [GitHub](https://github.com/MPCoreDeveloper/SharpCoreDB) · [官网](https://github.com/MPCoreDeveloper/SharpCoreDB) · 个人维护

**面向 .NET 团队的加密嵌入式数据库，含 gRPC 服务器模式**

SharpCoreDB 是一个 .NET 11 数据库引擎，提供嵌入式存储与 gRPC（HTTP/2+HTTP/3）服务器两种形态，内置 AES-256-GCM 加密、ACID 事务、向量检索、分析与 GraphRAG/图算法，SQL 方言与 SQLite 兼容。目标用户是希望在 .NET 生态内获得嵌入式简单性与网络数据库能力的开发团队。README 以版本发布记录为主要内容，给出核心套件、服务器集成套件与回归测试的测试数字，并附与 SQLite 的基准对比及其更正说明。安装通过 NuGet 提供，服务器提供 docker 镜像。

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
- AES-256-GCM 加密与 ACID 事务
- 内置向量检索、分析与 GraphRAG/图算法
- 通过 NuGet 发布 27 个包，服务器提供 docker 镜像

## 适用场景

- 在 .NET 应用中嵌入带加密的本地存储
- 通过 gRPC 提供网络数据库服务
- 在数据库内做向量检索与图算法分析

## 场景标签

`数据分析` `向量数据库` · 领域:效率与自动化

## 证据(README 行号)

> L5: **High-Performance Encrypted Database for .NET 11**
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e9cb33b73c63` · [字段定义](../../DATASET.md)*
