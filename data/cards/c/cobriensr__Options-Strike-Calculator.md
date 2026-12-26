# cobriensr/Options-Strike-Calculator

⭐ 24 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/cobriensr/Options-Strike-Calculator) · [官网](https://theta-options.com/) · 个人维护

**给 0DTE SPX 期权交易者提供定价计算与市场数据分析的平台**

面向 SPX/SPY 0DTE 期权交易的单人使用平台：基于 Black-Scholes 生成 delta 目标行权价表、铁鹰/BWB 盈亏与 PoP 计算，结合 9,102 天历史 VIX-SPX 区间数据给出 delta 上限建议；并接入 Schwab、Unusual Whales、GEXBot 实时数据展示 dealer gamma、资金流、日内异动提醒与持仓跟踪。AI 部分通过 Claude Opus 4.7 读取 Periscope 截图与结构化数据生成交易结构/入场/对冲建议，另带梯度提升模型的 Take-It 概率与 Python ML 研究管线。前端 React 19 + Vite，后端 Vercel Serverless，数据存 Neon Postgres 与 Upstash Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Black-Scholes 行权价表与铁鹰/BWB P&L、PoP 计算
- Claude Opus 4.7 图表分析：输出结构/delta/入场/对冲建议
- 实时 dealer gamma 与异动期权数据流（Schwab/Unusual Whales/GEXBot）
- 约 25,600 个 Vitest 测试与 43 个 Playwright E2E 用例

## 适用场景

- 为当日到期的 SPX/SPY 期权选择行权价与对冲方案
- 跟踪 dealer gamma 暴露与日内异动资金流
- 用 AI 读取 Periscope 截图生成入场与管理规则建议

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L1: # 0DTE Options Strike Calculator
> L46: Given a SPY/SPX price, VIX, and time, the calculator produces delta-targeted strike tables, full iron condor / BWB 
> L50: An owner-only AI analyze endpoint reads up to 2 Periscope screenshots (gamma and charm) plus structured flow, GEX, 

## 星数曲线

```mermaid
xychart-beta
    title "cobriensr/Options-Strike-Calculator 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-27 22 → 2026-12-26 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `37388c5a32a8` · [字段定义](../../DATASET.md)*
