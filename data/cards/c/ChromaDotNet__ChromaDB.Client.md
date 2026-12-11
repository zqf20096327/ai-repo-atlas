# ChromaDotNet/ChromaDB.Client

⭐ 37 · C# · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ChromaDotNet/ChromaDB.Client) · [官网](https://chromadotnet.org) · 组织维护

**给 .NET 开发者提供 Chroma 向量数据库的客户端库**

以 NuGet 包 ChromaDotNet.Client 发布的 .NET 客户端，面向使用 Chroma 与 Chroma Cloud 的 .NET 开发者，覆盖集合、租户与数据库的读写，带过滤条件的最近邻查询，分布式 Chroma 的 Search API 与 BM25 混合搜索，以及 OpenTelemetry 追踪与指标。为独立社区项目，与 Chroma Inc. 无隶属关系，是已废弃的 ssone95/ChromaDB.Client 的延续版，测试覆盖 Chroma 0.4.10 至 1.5.9，并附带备份恢复 CLI、依赖注入包与浏览器快速上手示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持集合/租户/数据库、记录读写与带过滤的最近邻查询
- 支持分布式 Chroma 的 Search API 与 BM25 混合搜索
- 提供 OpenTelemetry 追踪与指标
- 附带备份恢复库与独立 CLI 命令 chromadotnet

## 适用场景

- 在 .NET 应用中读写 Chroma 集合并执行相似度检索
- 构建 RAG 示例时接入 Chroma 向量数据库
- 备份与恢复 Chroma 集合
- 连接 Chroma Cloud 并使用其专属操作

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L13: _ChromaDB.Client_, published on NuGet as `ChromaDotNet.Client`, is a .NET client for Chroma and Chroma Cloud. It co
> L26: - CommunityToolkit.VectorData.Chroma: the Chroma provider for Microsoft.Extensions.VectorData, in the AI Community 

## 星数曲线

```mermaid
xychart-beta
    title "ChromaDotNet/ChromaDB.Client 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-10", "2026-12-11"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-12 36 → 2026-12-11 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2a0c3b4ded55` · [字段定义](../../DATASET.md)*
