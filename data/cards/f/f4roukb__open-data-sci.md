# f4roukb/open-data-sci

⭐ 38 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/f4roukb/open-data-sci) · 个人维护

**自托管的数据科学 AI agent：输入数据与目标，产出可检查的 notebook**

一个运行在用户自有基础设施上的数据科学/机器学习 agent：接收数据集和一条指令后执行探索、特征工程、建模、评估与可视化，输出标准 .ipynb、图表与文件。可在终端（TUI）、Python SDK 或 AWS 多租户服务形态运行；模型接入支持多家 LLM provider 及本地模型；notebook 在沙盒内核逐格执行，数据库连接不暴露密码。Windows 下代码不沙盒（除非 WSL2），notebook/数据库查询/computer use 仅限桌面版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整 ML 工作流：探索、清洗、特征工程、建模、评估、可视化、报告
- 支持多 provider 混用，可完全自托管模型使数据不出本地
- 最多 3 个并行 worker 分担独立子任务，内置统计/ML/AutoML 等技能
- 沙盒内核执行生成的代码并保存带输出的标准 notebook

## 适用场景

- 让 agent 完成数据集的初步探索和基线建模
- 在自家 AWS 账户内部署多租户数据科学服务
- 参加 Kaggle 类竞赛的自动化建模与提交
- 不外泄密码的前提下查询数据库并保存结果为 Parquet

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: Give OpenDataSci your data and a goal. It explores, engineers features, trains and evaluates models, and hands you 
> L13: - **Your model.** Anthropic, OpenAI, Gemini, Bedrock, Vertex AI, Azure, or a model you host yourself.
> L47: |**Full workflow**|Exploration, cleaning, feature engineering, modelling, evaluation, visualisation and reporting|

## 星数曲线

```mermaid
xychart-beta
    title "f4roukb/open-data-sci 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-28", "2026-12-31"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-12-01 37 → 2026-12-31 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `544bd20b74bb` · [字段定义](../../DATASET.md)*
