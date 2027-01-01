# southerncoder/my-Trading-Agents

⭐ 41 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/southerncoder/my-Trading-Agents) · 个人维护

**多智能体 LLM 股票分析工具，输出纸面交易建议**

基于 LangGraph 的多智能体流水线：先从 Yahoo Finance、新闻、社媒情绪、SEC 备案与宏观数据等来源采集信息并附出处，再由分析师、Bull/Bear 研究员、风险分析师与组合经理辩论生成带触发点与离场水平的纸面建议，不下单、不连券商。模型不内置，需在配置中自行选择本地服务器（Ollama/LM Studio）或 OpenAI/Anthropic/Google API key。夜间运行留存记录并按事后结果打分，本地 Web 应用展示结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 流水线含分析师、多空辩论、三风险分析师与组合经理
- 支持本地模型服务器（Ollama/LM Studio）或 OpenAI/Anthropic/Google API key
- 纸面组合与 SPY 对比记录与打分，无任何下单代码
- 可选 Zep Graphiti 记忆（Neo4j）保留历史运行所学

## 适用场景

- 夜间跑股票分析并复盘历史建议的得分
- 用本地模型做纸面交易研究
- 对比纸面建议与 SPY 的表现

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L9: A multi-agent LLM pipeline that gathers stock data, debates it and writes a paper call with reasoning, trigger and
> L20: - **Analyses it.** A LangGraph pipeline runs the analysts, Bull and Bear researchers, a Research Manager, a Trader,
> L33: PowerShell), and either a local model server (Ollama or LM Studio) or an API key for OpenAI, Anthropic or Google.

## 星数曲线

```mermaid
xychart-beta
    title "southerncoder/my-Trading-Agents 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-31 41 → 2027-01-01 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `872976349fae` · [字段定义](../../DATASET.md)*
