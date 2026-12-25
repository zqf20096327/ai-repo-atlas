# belos-street/stock-analytics-agent

⭐ 58 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/belos-street/stock-analytics-agent) · 个人维护 · 中文 README

**面向个人投资者的 LLM 股市投资分析智能体**

基于 LLM 的股市投资分析智能体，覆盖 A股、港股、美股、ETF、基金等品种。采用双模式架构：模式 1 将 AGENTS.md + 25 个投资 skill + 取数 CLI 组成技能包，由 Trae/Cursor 等 IDE Agent 直接加载；模式 2 为自托管 LangChain.js CLI Agent，内置 11 个取数/计算工具。收益、回撤、波动、beta 等指标由工具计算而非模型心算，回答附溯源清单与合规词表检查，持仓通过本地 position.md 配置。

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

- 一套技能资产两种运行时：托管 IDE Agent 直读与自托管 LangChain.js CLI
- 25 个投资分析 skill，按市场/ETF基金/个股估值分类
- 指标由 11 个工具计算并返回带来源与日期的统一信封
- 报告 --out 落盘并做结构检查与合规词表提示

## 适用场景

- 让 AI 帮我分析 A股/港股/美股个股基本面与估值
- 读取我的持仓配置自动给出组合再平衡建议
- 筛选对比基金或宽基/红利 ETF 并生成 Markdown 报告
- 在终端多轮对话中查询行情、K线与股息率

## 场景标签

`金融量化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L15: Stock Analytics Agent 是一个基于大语言模型（LLM）的股市投资分析智能体，专为个人投资者设计。它通过**模块化 Skill 架构** + **本地数据获取工具** + **AI Agent 双模式**，帮助投
> L19: - **🤖 双模式架构**：一套技能资产、两种运行时——**声明式托管**：`AGENTS.md` + skills + 取数 CLI 组成 Agent Skill Pack，由 IDE Agent 直接加载并复用宿主 LLM；*
> L35: |**适用**|Trae / Cursor / Codex 等 IDE Agent|终端独立对话，无需 IDE|

## 星数曲线

```mermaid
xychart-beta
    title "belos-street/stock-analytics-agent 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-21 58 → 2026-12-25 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `58d3b1b246b8` · [字段定义](../../DATASET.md)*
