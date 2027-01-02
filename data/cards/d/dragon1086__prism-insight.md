# dragon1086/prism-insight

⭐ 824 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/dragon1086/prism-insight) · [官网](https://prism-insight-landing.vercel.app/) · 个人维护 · 中文 README

**面向韩美股市的多智能体选股分析与自动交易系统**

覆盖韩国（KOSPI/KOSDAQ）与美国（NYSE/NASDAQ）市场的开源股票分析与交易系统：13+ 个专职 AI agent 按执行路径分组，负责异动股检测、技术面/资金面/行业/新闻等多节分析报告生成、买卖决策评分、模拟盘组合管理与交易日志反馈闭环。支持通过 OpenAI API key 或 ChatGPT Plus/Pro 订阅（Codex OAuth 代理）运行，报告输出多语言 PDF，可经韩国投资证券 API 实盘执行，并通过 Telegram 推送警报。README 自述交易表现为模拟账户结果，非投资建议。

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

- 13+ 个专职 AI agent 协作：异动检测、分析报告、买卖决策、交易日志复盘
- 支持 ChatGPT Plus/Pro 订阅经 Codex OAuth 代理运行，无需单独 API 计费
- 交易日志反馈闭环：历史触发胜率自动影响后续买入决策
- 提供快速启动脚本、Docker 部署与移动端 App（Google Play/App Store）

## 适用场景

- 每日自动扫描韩美市场异动股并生成多语言分析报告
- 用 AI agent 体系做模拟盘买卖决策与组合管理
- 通过 Telegram 接收实时警报并就 ETF 提问

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L23: > **AI-Powered Stock Market Analysis & Trading System**
> L172: PRISM-INSIGHT is a **completely open-source, free** AI-powered stock analysis system for **Korean (KOSPI/KOSDAQ)**
> L175: - **Surge Stock Detection** — Automatic detection of stocks with unusual volume/price movements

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `a30ed2929f67` · [字段定义](../../DATASET.md)*
