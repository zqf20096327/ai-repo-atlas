# TNT-Likely/PanWatch

⭐ 2,661 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/TNT-Likely/PanWatch) · [官网](https://github.com/TNT-Likely/PanWatch#quick-start) · 个人维护 · 中文 README

**自托管的 A股/港股/美股 AI 盯盘与持仓分析平台**

自托管 Web 应用，覆盖 A股、港股、美股的持仓管理、AI 研究分析、价格提醒与自动报告。核心机制为 TradingAgents 多智能体流程：四个分析师角色经多空辩论、风险审查后产出投资经理决策备忘录及推理链，3–5 分钟内推送到消息渠道。支持按交易日历调度的盘前/盘中/收盘 agent、模拟交易与 PWA/移动端连接。通过 Docker 部署，AI 服务端需用户自行配置 OpenAI 兼容供应商或本地模型；ETF 深度分析不含基金持仓、费率等结构化数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 九个 agent 的 TradingAgents 深度分析：多空辩论、风险审查、PM 决策备忘录
- 盘前/盘中/收盘定时 agent，自动过滤交易所休市日
- AND/OR 组合条件价格提醒与冷却/限额配置
- 支持 Telegram、企业微信、钉钉、飞书、Bark、Webhook 通知

## 适用场景

- 自托管盯盘工具，持仓异动时收到 AI 分析与提醒
- 对单个持仓发起多智能体深度研究并留存推理链
- 用模拟交易跟踪信号策略的净值表现
- 手机上通过 PWA 或 App 查看持仓与报告

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Monitor A-shares, Hong Kong, and U.S. stocks, manage your portfolios, and research ideas with TradingAgents. Self-h
> L25: > 🧠 **Start from a portfolio holding → let a nine-agent TradingAgents research team analyze it → follow the bull/be
> L152: Select the brain icon beside a holding to start TradingAgents deep analysis. Four analyst roles feed a bull/bear d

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `65b21608a827` · [字段定义](../../DATASET.md)*
