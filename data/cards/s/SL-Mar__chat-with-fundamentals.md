# SL-Mar/chat-with-fundamentals

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/SL-Mar/chat-with-fundamentals) · 个人维护

**本地 Rust 量化筛选工作台，可选 LLM 点评**

面向自主波段交易的本地 Rust 工作区：结合 TradingView 蜡烛图、市场简报、可复现的 Scanner 与可编辑 Views 库，配套 EODHD 数据源（筛选、日线、股息、新闻等 9 类 MCP 工具）。核心流程由本地规则驱动，多数提示词可在无语言模型时工作；可选接入本地 Ollama 或 OpenRouter 托管模型生成 View 布局与问题规划，发送前展示输入供确认。CWF 不下单，凭用户自带数据订阅运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地规则驱动的可审计动量筛选（Why these? 展示逐项判定依据）
- 可选本地 Ollama 或 OpenRouter 托管模型，发送前展示输入并校验结构化输出
- EODHD MCP 九类工具读取筛选、日线、股息、新闻、宏观序列
- 离线交互式演示（16 家虚构公司，无需安装或 API key）

## 适用场景

- 按动量规则筛选波段交易候选并逐项审计排名原因
- 用自然语言查询股息、市值、通胀等市场数据
- 以聊天方式生成并保存可复用的行情看板布局
- 离线用虚构数据练习筛选流程

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: Chat with Fundamentals (CWF) is a local Rust workspace for discretionary swing trading. It combines TradingView cand
> L53: These three prompts work without a language model. The first two use local daily data. The third needs EODHD access
> L111: **OpenRouter** for **AI View** receives one prompt plus the active market and existing block settings, including s

## 星数曲线

```mermaid
xychart-beta
    title "SL-Mar/chat-with-fundamentals 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-30 19 → 2027-01-01 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c14cc9c10277` · [字段定义](../../DATASET.md)*
