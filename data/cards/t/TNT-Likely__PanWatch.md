# TNT-Likely/PanWatch

⭐ 2,599 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/TNT-Likely/PanWatch) · [官网](https://github.com/TNT-Likely/PanWatch#quick-start) · 个人维护 · 中文 README

**自托管的 A股/港股/美股 AI 盯盘与持仓分析工具**

以 Docker 部署的自托管股票监控平台，覆盖中国大陆、香港和美国市场的股票与上市 ETF。核心机制：基于 TradingAgents 的多角色深度分析（分析师、多空辩论、风险审查、投资经理决策），支持按交易日历调度的盘前/盘中/收盘定时 Agent、组合条件价格提醒、模拟交易与权益曲线跟踪，结果可通过 Telegram、企业微信、钉钉、飞书、Bark 或 webhook 推送。可配置 OpenAI 兼容服务或经 Ollama 使用本地模型。限制：ETF 深度分析不提供持仓、费率等结构化数据；模拟交易未建模 ETF 的 T+0 例外与费率表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个 Agent 的 TradingAgents 研究流程：多空辩论、风险审查与 PM 决策备忘录
- 盘前/盘中/收盘定时 Agent，内置 2026 年市场日历并过滤非交易日
- 价格提醒支持 AND/OR 组合条件、冷却、每日限额与多通知渠道
- 模拟交易含 T+1/T+2 结算规则与市场本地时钟处理

## 适用场景

- 自托管盯盘多账户持仓并获取 AI 深度分析
- 设置多条件价格提醒并通过即时通讯工具接收推送
- 用模拟交易跟踪策略的权益曲线和绩效

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Monitor A-shares, Hong Kong, and U.S. stocks, manage your portfolios, and research ideas with TradingAgents. Self-h
> L25: > 🧠 **Start from a portfolio holding → let a nine-agent TradingAgents research team analyze it → follow the bull/be
> L62: |**AI research**|Follow technical, sentiment, news, and fundamentals analysis through debate, risk review, and a po

## 星数曲线

```mermaid
xychart-beta
    title "TNT-Likely/PanWatch 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 2173 --> 2637
    line [2269, 2298, 2309, 2313, 2335, 2211, 2412, 2444, 2453, 2481, 2494, 2507, 2509, 2520, 2531, 2532, 2536, 2555, 2556, 2558, 2564, 2568, 2573, 2576, 2592, 2599, 2599]
```

2026-10-29 2,269 → 2026-12-01 2,599（+330）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2571e0213857` · [字段定义](../../DATASET.md)*
