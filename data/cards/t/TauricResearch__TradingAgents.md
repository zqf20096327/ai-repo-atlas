# TauricResearch/TradingAgents

⭐ 127,354 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/TauricResearch/TradingAgents) · [官网](https://tauric.ai) · 组织维护

**面向投资研究的终端多智能体金融研究助手**

TradingAgents 是一个终端形态的 agentic 金融研究工具：主 agent 负责规划研究、调用数据与计算工具，并按需向股权研究、宏观策略、量化研究、风险分析四个专职 agent 分派任务，各自独立上下文运行。回答中每个数字均标注来源并附编号来源列表；已知研究类型走预置技能（公司分析、DCF 估值、技术分析、组合风险评估等），用户可用 Markdown 文件自行添加 agent 与技能。通过安装脚本或 npm 安装，运行需配置 API key 或自托管模型地址。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 14,23 位贡献者
- 涨星:近 1 天 **+244**(自 20261016 起算)
- 平台:WINDOWS · 协议:OPENAI-API / OLLAMA

## 能力要点

- 主 agent 协调四个专职 agent（股权/宏观/量化/风险），各自独立上下文
- 回答中每个数字标注来源并附编号来源列表
- 预置估值、市场、风险等研究技能，可用 Markdown 文件自定义 agent 与技能
- 支持多种模型后端，包括自托管 vLLM/Ollama 与 ChatGPT 订阅登录

## 适用场景

- 对公司财报、估值与行业做结构化研究并生成带来源的报告
- 分析仓位风险与可能触发亏损的因素
- 导出会话为 PDF 报告或 Markdown 留存

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L86: The main agent plans the research, reads what the question needs with its data tools, and works the numbers
> L91: |Equity Research|a company's statements, filings, estimates, valuation, ownership and news|
> L58: |Self-hosted models (vLLM, Ollama)|its address and model|

## 星数曲线

```mermaid
xychart-beta
    title "TauricResearch/TradingAgents 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 123492 --> 127705
    line [123843, 123933, 124031, 124125, 124238, 124385, 124562, 125041, 125449, 125606, 125742, 125941, 126050, 126117, 126204, 126284, 126395, 126447, 126575, 126675, 126775, 126866, 126976, 127069, 127169, 127255, 127354]
```

2026-11-27 123,843 → 2026-12-26 127,354（+3,511）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2a0c5971e51a` · [字段定义](../../DATASET.md)*
