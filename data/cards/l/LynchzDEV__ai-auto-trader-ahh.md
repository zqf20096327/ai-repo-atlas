# LynchzDEV/ai-auto-trader-ahh

⭐ 20 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/LynchzDEV/ai-auto-trader-ahh) · [官网](https://demo-trade.lynchz.dev/) · 个人维护 · 中文 README

**面向交易者的加密货币合约自动交易平台，多智能体辩论决策**

以 Go 编写后端、React 构建前端的加密货币期货自动交易平台。决策流程为技术指标计算、趋势门槛校验、LLM 生成 JSON 交易决策、风险校验后以 bracket order 执行，默认 5 分钟循环。默认 decision_mode 为 rules，不调用 LLM 且不产生费用；llm/debate 模式需 OPENROUTER_API_KEY 且受每日预算约束。Paper 模式无需交易所 API key，市场数据按 Binance/OKX/Bybit 公开源回退。提供回测、Grok desk 只读视图与 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 AI 角色辩论共识决策（Bull/Bear/Analyst/Contrarian/Risk Manager）
- 15+ 层风控：入场过滤、多周期确认、OI 分析与仓位管理
- Paper 模式无需 API key，多数据源回退，含手续费/滑点/资金费模拟
- 默认 rules 模式不调用 LLM，LLM 调用受每日预算限制并缓存可回放

## 适用场景

- 在 Binance Futures 上进行模拟盘（paper）策略验证与回测
- 用多智能体辩论 + 规则引擎自动执行合约交易
- 通过 React 仪表盘监控持仓、权益曲线与策略排名

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L9: An advanced AI-powered cryptocurrency futures trading platform that leverages multi-agent debate consensus, comprehe
> L147: 1. A rules engine (EMA 20/50, RSI reclaim, ADX regime, ATR stop and target) decides on the closed bar.
> L150: 4. An LLM is called only when a rules entry fires or the regime changes, and only if today's estimated spend is un

## 星数曲线

```mermaid
xychart-beta
    title "LynchzDEV/ai-auto-trader-ahh 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-18", "2026-12-23"]
    y-axis "stars" 16 --> 21
    line [17, 18, 20, 20]
```

2026-11-24 17 → 2026-12-23 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7280e30b1cf2` · [字段定义](../../DATASET.md)*
