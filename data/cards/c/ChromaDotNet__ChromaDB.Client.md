# ChromaDotNet/ChromaDB.Client

⭐ 37 · C# · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ChromaDotNet/ChromaDB.Client) · [官网](https://chromadotnet.org) · 组织维护

**.NET 开发者的 Chroma 向量数据库客户端库**

发布于 NuGet 的 ChromaDotNet.Client 是 .NET 平台的 Chroma 客户端，覆盖单节点与分布式 Chroma（1.5.9 版本内经 CI 测试）。提供集合、租户与数据库管理，记录读写、带过滤条件的最近邻查询，分布式 Search API 与 BM25 混合搜索，以及 OpenTelemetry 追踪与指标。附带依赖注入包、备份恢复库与独立 CLI 命令 chromadotnet，支持 NativeAOT 与裁剪。声明为独立社区项目，与 Chroma Inc. 无隶属关系，是已弃用的原 ChromaDB.Client 包的延续。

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

- 覆盖集合/租户/数据库管理与带过滤的最近邻查询
- 支持分布式 Chroma Search API 与 BM25 混合搜索
- 提供依赖注入包、备份恢复库与无需 .NET 运行时的 chromadotnet CLI
- OpenTelemetry 追踪与指标，支持 trimming 与 NativeAOT

## 适用场景

- 在 .NET 应用中接入 Chroma 向量数据库做相似度检索
- 为 RAG 应用提供 Chroma 的 .NET 存储层
- 用 chromadotnet 命令备份与恢复 Chroma 集合
- 接入 Chroma Cloud 或自托管单节点/分布式 Chroma

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L13: _ChromaDB.Client_, published on NuGet as `ChromaDotNet.Client`, is a .NET client for Chroma, on a single node and d
> L20: > ChromaDotNet is an independent community project that provides .NET libraries and tools for Chroma. Independent p

## 星数曲线

```mermaid
xychart-beta
    title "ChromaDotNet/ChromaDB.Client 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-26 36 → 2026-12-25 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5a3fe8f332f5` · [字段定义](../../DATASET.md)*
