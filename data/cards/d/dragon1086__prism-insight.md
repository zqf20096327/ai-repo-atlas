# dragon1086/prism-insight

⭐ 824 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/dragon1086/prism-insight) · [官网](https://prism-insight-landing.vercel.app/) · 个人维护

**面向韩美股市投资者的多 agent 股票分析与自动交易系统**

开源的 AI 股票分析与交易系统，覆盖韩国（KOSPI/KOSDAQ）与美国（NYSE/NASDAQ）市场：多组专用 AI agent 协作完成异动股检测、生成技术面/资金面/新闻等分节分析报告、模拟买卖决策，并可通过韩国投资证券 API 执行实盘下单。核心机制包括基于规则的市场状态判定、交易日志反馈回路将历史胜率纳入买入决策、Telegram 多语言推送与 ETF 问答。支持 OpenAI API key 或 ChatGPT Plus/Pro 订阅（Codex OAuth）运行，README 明确声明模拟结果不构成投资建议，且韩国第二季收益落后于 KOSPI 指数。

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

- 多组专用 AI agent 按执行路径分组：宏观、个股分析、策略、交易、日志与沟通
- 交易日志反馈回路：历史触发胜率自动影响后续买入决策
- 通过 Korea Investment & Securities API 执行真实下单
- 支持 ChatGPT Plus/Pro 订阅经 Codex OAuth 代理运行，无需 API key

## 适用场景

- 每日自动检测韩美市场异动股并生成分析报告
- 用 AI agent 做模拟盘买卖决策与组合管理
- 通过 Telegram 机器人接收多语言异动推送与 ETF 问答

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L23: > **AI-Powered Stock Market Analysis & Trading System**
> L25: > 13+ specialized AI agents collaborate to detect surge stocks, generate analyst-grade reports, and execute trades 
> L172: PRISM-INSIGHT is a **completely open-source, free** AI-powered stock analysis system for **Korean (KOSPI/KOSDAQ)**

## 星数曲线

```mermaid
xychart-beta
    title "dragon1086/prism-insight 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 816 --> 825
    line [817, 818, 819, 820, 821, 822, 823, 824, 824]
```

2026-12-04 817 → 2027-01-02 824（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `42f87a1af404` · [字段定义](../../DATASET.md)*
