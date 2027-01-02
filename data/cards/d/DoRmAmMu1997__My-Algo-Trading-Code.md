# DoRmAmMu1997/My-Algo-Trading-Code

⭐ 31 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/DoRmAmMu1997/My-Algo-Trading-Code) · 个人维护

**面向印度指数期权交易者的多策略回测与模拟交易套件**

Python 编写的 NIFTY/BANKNIFTY/FINNIFTY 指数期权交易系统：通过 Dhan API 下载市场数据，对约 29 个日内策略（Renko、EMA、CPR 族、ORB 等）做回测，并以多线程 runner 并行跑纸面交易；默认纸面交易，需全局与策略级双重开关才接入真实券商（支持 Kotak Neo、Shoonya、Flattrade、Dhan、Zerodha、mStock 六家）。含入场/出场确认、日最大亏损 kill-switch、崩溃恢复等安全机制，提供 Telegram 通知、可选仪表盘与 Google Sheets 记账。另含两个可选 LLM 交易 agent（Claude 的 SL hunting 策略、Codex 的 CPR 策略），默认关闭。面向有 DhanHQ 账户的印度期权交易者与 Python 开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 CLI 管道：fetch-data → backtest → 多线程纸面交易 run
- ~29 个核心策略并行运行，另有可选的 Claude 与 Codex AI 交易 agent
- 六家券商统一接口，默认纸面交易且需双重开关才实盘
- 逐笔成交确认、日最大亏损 kill-switch、崩溃持久化会话状态

## 适用场景

- 实盘前对多个日内期权策略并行做纸面验证
- 复用共享行情、订单对账与熔断等交易基础设施的代码示例
- 在浏览器沙箱中用 23 个指标自建策略并回测五年数据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: **A multi-strategy NIFTY index-options trading system in Python. It downloads market data, backtests strategies on i
> L12: - **~29 core strategies** (Renko, EMA, Heikin-Ashi, CPR family, Supertrend, ORB, hedged puts, long strangle, short 
> L108: - An **optional, opt-in LLM trading agent** — the "sl_hunting_ai_agent" — a Claude agent that trades a discretiona

## 星数曲线

```mermaid
xychart-beta
    title "DoRmAmMu1997/My-Algo-Trading-Code 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-14", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 22 --> 32
    line [23, 24, 25, 27, 31, 31]
```

2026-12-04 23 → 2027-01-02 31（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0fc9c8b01da7` · [字段定义](../../DATASET.md)*
