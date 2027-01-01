# DoRmAmMu1997/My-Algo-Trading-Code

⭐ 31 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/DoRmAmMu1997/My-Algo-Trading-Code) · 个人维护

**面向印度指数期权的多策略回测与模拟交易套件**

Python 算法交易系统：一条 CLI 流水线（fetch-data → backtest → run）下载 DhanHQ 一分钟历史数据，回测约 29 个策略并以多线程方式并行模拟交易，支持六家经纪商的实盘切换（默认 paper，双重开关门控）。安全机制包括成交确认、每日最大亏损 kill-switch、行情健康门与崩溃恢复。含两个可选关闭的 AI agent（Claude 的 SL hunting 策略、Codex 的 CPR Trend-Day Rider）。MIT 许可的个人研究代码，非投资建议，需自行验证策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 CLI 流水线覆盖取数、回测、多线程并行模拟交易
- 六家经纪商统一接口，未知经纪商名失败回退到 paper 模式
- 可选 Claude/Codex LLM trading agent，默认关闭且仅 paper
- 成交确认、kill-switch、配置漂移审计等安全机制

## 适用场景

- 在 DhanHQ 账户下并行模拟测试多个日内期权策略
- 参考多线程交易 runner 的工程实现（行情共享、经纪商抽象、订单对账）
- 回测五年印度指数数据评估策略盈亏

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **A multi-strategy NIFTY index-options trading system in Python. It downloads market data, backtests strategies on i
> L12: - **~29 core strategies** (Renko, EMA, Heikin-Ashi, CPR family, Supertrend, ORB, hedged puts, long strangle, short 
> L107: - An **optional, opt-in LLM trading agent** — the "sl_hunting_ai_agent" — a Claude agent that trades a discretiona

## 星数曲线

```mermaid
xychart-beta
    title "DoRmAmMu1997/My-Algo-Trading-Code 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-14", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 22 --> 32
    line [23, 24, 25, 27, 31, 31]
```

2026-12-03 23 → 2027-01-01 31（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6de127f7aad7` · [字段定义](../../DATASET.md)*
