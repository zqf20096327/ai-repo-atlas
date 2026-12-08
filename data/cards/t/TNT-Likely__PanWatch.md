# TNT-Likely/PanWatch

⭐ 2,650 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/TNT-Likely/PanWatch) · [官网](https://github.com/TNT-Likely/PanWatch#quick-start) · 个人维护 · 中文 README

**自托管 AI 股票盯盘工具：持仓分析与实时提醒**

自托管 Web 服务（PWA），监控 A股/港股/美股：管理多个券商账户持仓与盈亏、AI 评分机会列表、条件组合价格提醒、模拟交易与权益曲线，并接入 TradingAgents 九代理研究流程（技术/情绪/新闻/基本面分析师→多空辩论→风控→投资经理决策备忘录）。定时代理按交易日历执行盘前/盘中/收盘任务，结果经 Telegram、企业微信、钉钉、飞书、Bark 或 webhook 推送。通过 Docker 部署，接入 OpenAI 兼容服务商或 Ollama 本地模型；ETF 深度分析暂不含基金持仓、费率等结构化数据。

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

- TradingAgents 深度分析：分析师、多空辩论、风控与 PM 决策及推理轨迹
- 盘前/盘中/收盘定时代理，按交易所日历过滤节假日
- 价格提醒支持 AND/OR 条件、冷却、日限与多通知渠道
- 模拟交易含 T+1/T+2 结算与两地日历的本地化规则

## 适用场景

- 自托管盯盘工具监控多市场持仓并接收实时提醒
- 用多代理研究流程生成个股深度分析报告
- 用模拟交易跟踪信号的模拟表现
- 在手机上通过 PWA 或原生 App 查看盯盘结果

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L1: PanWatch — Self-hosted AI stock monitoring
> L25: > 🧠 **Start from a portfolio holding → let a nine-agent TradingAgents research team analyze it → follow the bull/be
> L94: 3. In the main tour, configure a service in **Settings → AI Services**, set the default model, and test the connect

## 星数曲线

```mermaid
xychart-beta
    title "TNT-Likely/PanWatch 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2389 --> 2673
    line [2412, 2444, 2453, 2481, 2494, 2507, 2509, 2520, 2531, 2532, 2536, 2555, 2556, 2558, 2564, 2568, 2573, 2576, 2592, 2599, 2605, 2608, 2614, 2619, 2636, 2650, 2650]
```

2026-11-08 2,412 → 2026-12-08 2,650（+238）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `3154913b4091` · [字段定义](../../DATASET.md)*
