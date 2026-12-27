# f4roukb/open-data-sci

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/f4roukb/open-data-sci) · 个人维护

**自托管的数据科学/机器学习 AI agent**

OpenDataSci 是一个运行在用户自有基础设施上的数据科学 agent：接收数据与目标后自动执行探索、特征工程、建模、评估与报告，产出可检查的 notebook、图表和文件。支持 TUI、Python SDK、A2A HTTP 服务三种使用方式；LLM 提供商可自选（含本地模型），笔记本在沙箱内核中逐步运行，数据集画像以 Markdown 持久化，数据库连接凭据不暴露给 agent。桌面版支持笔记本与数据库查询，AWS 后端（S3/DynamoDB/Bedrock AgentCore）提供多租户服务形态。Apache 2.0 许可。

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

- 全流程数据科学工作流：探索、清洗、特征工程、建模、评估、可视化、报告
- 支持 Anthropic/OpenAI/Gemini/Bedrock/Vertex/Azure/Ollama/vLLM 等多种提供商并可混合使用
- 沙箱执行：限制生成代码的写入范围与网络访问，数据库密码不透传
- Kaggle Playground S6E5 一次运行进入 3000+ 队的前 30%

## 适用场景

- 让 agent 完成数据集首轮探索与基线建模
- 在自有机器或 AWS 账户内运行不外发数据的数据科学任务
- 以 A2A 服务形式把 agent 集成到自己的 Web 应用
- 团队以 Agent Skills 格式沉淀领域方法论供 agent 调用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **The open-source data scientist you run on your own infrastructure, with the model you choose.**
> L11: Give OpenDataSci your data and a goal. It explores, engineers features, trains and evaluates models, and hands you 
> L47: |**Full workflow**|Exploration, cleaning, feature engineering, modelling, evaluation, visualisation and reporting|

## 星数曲线

```mermaid
xychart-beta
    title "f4roukb/open-data-sci 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-28 37 → 2026-12-27 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `51a5eacce2ec` · [字段定义](../../DATASET.md)*
