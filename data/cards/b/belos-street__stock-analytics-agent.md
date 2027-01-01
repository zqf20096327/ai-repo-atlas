# belos-street/stock-analytics-agent

⭐ 59 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/belos-street/stock-analytics-agent) · 个人维护 · 中文 README

**面向个人投资者的 LLM 股市分析智能体（A股/港美股/ETF/基金）**

基于大语言模型的股市投资分析智能体，覆盖 A股、港股、美股、ETF、基金与债券品种，提供 25 个投资分析 skill 与 12 个本地取数/计算工具。采用双运行时架构：模式 1 由 IDE Agent 直接加载 AGENTS.md + 技能包（复用宿主 LLM，无需 API key）；模式 2 为自托管 LangChain.js CLI Agent，需配置 OpenAI 兼容端点。收益、回撤、波动、相关性等指标由工具计算，回答附溯源清单，模型自发写文件需审批确认。仅支持个人学习用途，不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套技能资产、两种运行时：托管 IDE Agent 模式与自托管 LangChain.js CLI 模式
- 25 个投资分析 skill + 12 个工具，指标由工具计算并附溯源清单
- StateGraph 图运行时含校验/修订/审批/恢复，checkpoint 落地支持 --resume 跨进程恢复
- 支持 OpenAI 兼容端点（DeepSeek/MoonShot 等）配置

## 适用场景

- 让 AI 帮我分析 A股个股基本面和估值
- 管理我的持仓并在多轮对话中查看表现
- 筛选和对比基金、做资产配置再平衡
- 生成带结构检查的 Markdown 投资分析报告

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: Stock Analytics Agent 是一个基于大语言模型（LLM）的股市投资分析智能体，专为个人投资者设计。它通过**模块化 Skill 架构** + **本地数据获取工具** + **AI Agent 双模式**，帮助投
> L19: - **🤖 双模式架构**：一套技能资产、两种运行时——**声明式托管**：`AGENTS.md` + skills + 取数 CLI 组成 Agent Skill Pack，由 IDE Agent 直接加载并复用宿主 LLM；*

## 星数曲线

```mermaid
xychart-beta
    title "belos-street/stock-analytics-agent 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-12-21 58 → 2027-01-01 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cddc656be37f` · [字段定义](../../DATASET.md)*
