# microsoft/experiment-catalog

⭐ 10 · C# · MIT · 推送 2026-12-11 · [GitHub](https://github.com/microsoft/experiment-catalog) · 组织维护

**团队级 AI/ML 实验结果编目与基线对比工具**

由 .NET API、Svelte 前端、Python CLI 与 MCP 接口组成的实验管理工具：按项目/实验/集合层级存储评估运行数据（存于 Azure Blob Storage），支持设定基线、按集合或按 ref 对比指标、聚合 precision/recall/F1、用指标/标签/自定义表达式过滤结果，并可导出原始指标。面向运行迭代式评估流程的团队，支持从 CSV 或 notebook 发布指标。部署依赖 Azure Storage（本地可用 Azurite 模拟）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 catalog API、Svelte UI、Python CLI 与 MCP 工具四类组件
- 按项目/实验/集合/ref 层级组织评估运行并支持基线对比
- 指标、标签、ref 边界与自由表达式多种过滤方式
- 提供 make 驱动的确定性开发与 CI 命令

## 适用场景

- 跟踪多轮评估运行并与基线指标对比
- 识别指标回退或提升的项目
- 从 CSV 文件或 notebook 发布评估指标
- 通过 MCP 接口在 agent 工作流中操作项目与实验数据

## 场景标签

`MLOps` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: A tool for cataloging, comparing, and analyzing experiment results. The Experiment Catalog enables teams to track ev
> L35: |**catalog**|ASP.NET Core API that stores experiment data in Azure Blob Storage|
> L36: |**MCP interface**|MCP tools hosted by the catalog API for project, experiment, and analysis actions|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/experiment-catalog 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `04c1ec8eec1d` · [字段定义](../../DATASET.md)*
