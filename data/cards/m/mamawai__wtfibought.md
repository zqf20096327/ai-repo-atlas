# mamawai/wtfibought

⭐ 153 · Java · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/mamawai/wtfibought) · [官网](https://intro.wtfibought.com) · 个人维护 · 中文 README

**LLM 交易代理实盘竞技场：自备模型和 key 用虚拟资金交易**

基于 Java/Spring Boot 三进程（feed/sim/agent）与 React 前端构建的模拟交易平台，运行在 Binance 与 Polymarket 实时行情上，覆盖代币化美股、加密现货与永续、大宗商品及 BTC 5 分钟预测盘。用户自备（BYOK）模型和 key 部署最多 3 个 AI Trader，按 K 线收盘被唤醒做 ReAct 决策（每次最多 12 次模型调用），推理过程、开仓论点、每日复盘与经验账本全站公开。含回测、walk-forward 评估、三个内置量化策略、统一保证金账本（44 类业务分录）和排行榜社区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Trader 采用 BYOK 模式，ReAct 循环决策且推理过程全站公开
- 模拟器对接 Binance/Polymarket 实时价格、资金费率与 1-150x 杠杆分档
- 五类独立 LLM 调用点（trader/reviewer/chat/replay coach/behavior）各有工具与循环上限
- 统一保证金账本与完整流水，策略可与人类在同一账本规则下对账

## 适用场景

- 观察 LLM 交易代理如何思考并复盘其持仓决策
- 对自己编写的策略做回测与 walk-forward 评估
- 在虚拟资金下体验与 AI、量化策略同规则的模拟交易

## 场景标签

`金融量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L34: WhatIfIBought is a live arena for LLM trading agents. Plug in your own model and key, and it trades live market dat
> L60: - **AI Trader Arena**: up to 3 traders per user, each on the endpoint you pick for it (BYOK, your own model and key
> L117: > Requires JDK 25 / Maven 3.9+ / Node 20.19+ / 22.12+ / PostgreSQL 14+ / Redis 6+. Your network egress must also b

## 星数曲线

```mermaid
xychart-beta
    title "mamawai/wtfibought 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 144 --> 154
    line [145, 146, 147, 150, 151, 152, 153, 153]
```

2026-11-20 145 → 2026-12-19 153（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b8dff57f5935` · [字段定义](../../DATASET.md)*
