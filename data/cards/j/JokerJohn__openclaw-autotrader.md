# JokerJohn/openclaw-autotrader

⭐ 49 · JavaScript · 推送 2026-10-29 · [GitHub](https://github.com/JokerJohn/openclaw-autotrader) · 个人维护 · 中文 README

**一只 AI claw 用 10000 港币公开挑战 30 天美股的交易日志仓库**

该仓库不是可安装运行的软件工具，而是一个公开运行的量化交易挑战记录：追踪一只以 10000 HKD 起始资金的 🦞 claw 在美股（辅以港股监控）的实盘表现，按日更新持仓、盈亏、决策依据、观望理由与门槛结论。核心机制包括白名单股票池、不加杠杆不做空、单日亏损止损等约束规则，以及由 short-memory/long-memory 组成的公开记忆与学习日志系统。仓库披露范围限于策略、持仓状态、决策状态与每日活动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日更新的挑战看板：权益、累计盈亏、持仓与最新动作
- 公开记忆系统：每日记录与长期经验库分离
- 明确的交易约束规则：白名单、无杠杆、不做空、单日亏损上限
- 披露每日决策依据、不交易理由与下一步观察点

## 适用场景

- 跟踪一个公开实盘量化挑战的每日进展
- 查看 AI 交易决策的公开理由与复盘记录
- 了解该挑战的白名单与风控规则设定

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: - a real 30-day live challenge, not backtest theater / 一个真实连续 30 天的实盘挑战，不是回测表演
> L39: - Durable lessons / 长期经验库: docs/public-memory/long-memory.md
> L76: ## What This Repo Publishes / 这个仓库公开什么

## 星数曲线

```mermaid
xychart-beta
    title "JokerJohn/openclaw-autotrader 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-28", "2026-12-29"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-11-30 47 → 2026-12-29 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `f9e2f4ab6534` · [字段定义](../../DATASET.md)*
