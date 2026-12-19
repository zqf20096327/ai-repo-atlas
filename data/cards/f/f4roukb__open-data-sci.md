# f4roukb/open-data-sci

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/f4roukb/open-data-sci) · 个人维护

**面向数据科学/机器学习的自主 AI agent，端到端完成分析建模**

OpenDataSci 是一个专注数据科学与机器学习的 AI agent：自动规划、编写并执行代码、自我纠错，并在会话间持久化数据模式、画像与笔记。工作流覆盖 EDA、清洗、特征工程、建模、评估与报告，在沙箱内运行 shell/Python，可并行最多 3 个子代理，通过内置 TUI、Python SDK 和 A2A 三种方式接入。可运行于桌面或 AWS 云（S3/DynamoDB/Bedrock AgentCore 后端），后端接口可替换以支持其他部署，兼容自托管 OpenAI 兼容服务器。安装说明位于 library README。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整 ML 工作流：EDA、清洗、特征工程、建模、评估、可视化、报告
- 跨会话积累项目知识（数据 schema、画像、笔记）
- 支持 TUI、Python SDK 与 A2A 协议三种接入方式
- 桌面与 AWS 云双形态，依赖接口可替换

## 适用场景

- 给定数据文件后自动完成探索性分析与基线建模
- 减少重复的特征工程与 EDA 工作量
- 将 agent 以 A2A/HTTP 服务形式接入自有应用
- 用自有 skill 文件注入领域知识并跨运行复用

## 场景标签

`数据分析` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L9: OpenDataSci is a secure AI agent specialized in data science and machine learning. It works autonomously: plans, cod
> L36: |**Full workflow**|EDA, cleaning, feature engineering, modelling, evaluation, visualisation, reporting|
> L73: The agent is one LangGraph state machine (plan, execute, notebook, computer use, self-review) that is handed every 

## 星数曲线

```mermaid
xychart-beta
    title "f4roukb/open-data-sci 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-20 37 → 2026-12-19 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `590485440e86` · [字段定义](../../DATASET.md)*
