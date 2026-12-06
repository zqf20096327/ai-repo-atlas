# MPCoreDeveloper/SharpCoreDB

⭐ 45 · C# · MIT · 推送 2026-12-05 · [GitHub](https://github.com/MPCoreDeveloper/SharpCoreDB) · [官网](https://github.com/MPCoreDeveloper/SharpCoreDB) · 组织维护

**面向 .NET 团队的加密嵌入式数据库，带 gRPC 服务与向量/GraphRAG 能力**

SharpCoreDB 是一个 .NET 11 原生数据库，提供嵌入式引擎与 gRPC 服务器两种部署模式，支持 AES-256-GCM 加密、ACID、向量搜索、图算法与分析功能。SQL 方言兼容 SQLite，提供 EF Core、linq2db 等提供程序。要求 .NET 11 SDK 构建，运行时覆盖 Windows/Linux/macOS 的 x64 与 arm64。图形查看器已迁至独立仓库 SCDMS。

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

- 嵌入式引擎与 gRPC 服务器（HTTP/2 + HTTP/3）同一生态
- AES-256-GCM 静态加密与单文件加密存储
- 内置向量搜索、图算法与 GraphRAG 工具
- 发布 win/linux/osx 的 x64 与 arm64 六种运行时

## 适用场景

- .NET 应用内嵌加密数据存储，无需外部数据库服务
- 通过 gRPC 提供网络数据库访问并配合 TLS/JWT/RBAC
- 需要向量搜索与 GraphRAG 的 .NET 数据栈

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L17: SharpCoreDB is for .NET teams that want **SQLite-like simplicity**, **enterprise-grade security**, and **server-sca
> L22: - Built-in **vector search**, **advanced analytics**, and **GraphRAG/graph algorithms**
> L124: - **Runtimes shipped:** `win-x64`, `win-arm64`, `linux-x64`, `linux-arm64`, `osx-x64`, `osx-arm64`.

## 星数曲线

```mermaid
xychart-beta
    title "MPCoreDeveloper/SharpCoreDB 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-28", "2026-12-05", "2026-12-06"]
    y-axis "stars" 42 --> 46
    line [43, 44, 45, 45]
```

2026-11-06 43 → 2026-12-06 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a5b74cbabe1f` · [字段定义](../../DATASET.md)*
