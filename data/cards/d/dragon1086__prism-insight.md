# dragon1086/prism-insight

⭐ 821 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/dragon1086/prism-insight) · [官网](https://prism-insight-landing.vercel.app/) · 个人维护

**给投资者的多 Agent 股票分析与自动交易系统**

面向韩国（KOSPI/KOSDAQ）与美股（NYSE/NASDAQ）市场的开源 AI 股票分析与交易系统：由按执行路径分组的多个专职 agent 协作完成异动股筛选、六段式分析师报告生成、买卖决策与仓位管理。交易遵循 O'Neil 式趋势跟随流程（小首仓、情景加仓、龙头持有、再入场），并通过交易日志反馈循环用历史触发胜率影响后续买入决策。支持 OpenAI API key 或 ChatGPT Plus/Pro 订阅（Codex OAuth）驱动，提供 Python 与 Docker 两种运行方式，并通过韩国投资证券 API 执行真实下单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13+ 专职 AI agent 分组协作：宏观、个股分析、策略、交易、日志与沟通
- 交易日志反馈循环：历史触发胜率自动影响未来买入决策
- 支持 ChatGPT Plus/Pro 订阅通过 Codex OAuth Proxy 运行，无需 API key
- 多语言报告（EN/JA/ZH/ES）与 Telegram 实时播报集成

## 适用场景

- 每日自动监控美股和韩股异动并生成分析师报告
- 用模拟账户验证 AI 买卖决策后再接入实盘
- 通过 Telegram 频道接收多语言盘面告警与问答

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L25: > 13+ specialized AI agents collaborate to detect surge stocks, generate analyst-grade reports, and execute trades 
> L172: PRISM-INSIGHT is a **completely open-source, free** AI-powered stock analysis system for **Korean (KOSPI/KOSDAQ)**
> L178: - **Automated Trading** — Real execution via Korea Investment & Securities API

## 星数曲线

```mermaid
xychart-beta
    title "dragon1086/prism-insight 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-27"]
    y-axis "stars" 813 --> 822
    line [814, 816, 817, 818, 819, 820, 821, 821]
```

2026-11-28 814 → 2026-12-27 821（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `979950311946` · [字段定义](../../DATASET.md)*
