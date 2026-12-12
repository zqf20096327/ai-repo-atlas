# nolancacheux/AI-Agent-Grok-Trading-System

⭐ 10 · Python · MIT · 推送 2026-02-16 · [GitHub](https://github.com/nolancacheux/AI-Agent-Grok-Trading-System) · 个人维护

**用 xAI Grok 分析市场、经盈透证券自动执行交易的 AI 交易系统**

前后端分离的自主交易系统：后端为 FastAPI，通过 ib_insync 连接盈透证券网关执行订单，调用 xAI Grok 模型分析市场并产生买入/卖出/持有决策，按可配置间隔自动运行交易循环，并提供自我复盘机制让模型回顾历史交易调整策略。前端为 Next.js 14 仪表盘，展示持仓、盈亏与决策记录。要求本地运行 IBKR Gateway/TWS，README 声明仅供教育用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Grok 模型生成市场分析与交易决策，经 IBKR 下单执行
- 自我复盘机制：AI 回顾历史交易并调整策略
- Next.js 仪表盘实时展示持仓、盈亏与决策历史
- 提供手动/自动两种模式与可配置交易间隔

## 适用场景

- 接入盈透证券账户让 AI 按周期自动分析并下单
- 通过仪表盘监控组合价值、持仓与每笔 AI 决策
- 以纸面交易方式测试 AI 交易策略

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: Autonomous AI-powered trading system using xAI's Grok model for market analysis and order execution via Interactive 
> L9: - **AI-Powered Analysis**: Grok model analyzes market conditions and makes trading decisions

## 星数曲线

```mermaid
xychart-beta
    title "nolancacheux/AI-Agent-Grok-Trading-System 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a6425e039875` · [字段定义](../../DATASET.md)*
