# mamawai/wtfibought

⭐ 151 · Java · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/mamawai/wtfibought) · [官网](https://intro.wtfibought.com) · 个人维护 · 中文 README

**LLM 交易 Agent 实盘竞技场：自带模型与 API key 模拟交易**

以 Java/Spring Boot 三进程（feed/sim/agent）+ React 前端构成的 LLM 交易模拟平台：接入 Binance 与 Polymarket 实时行情，用虚拟资金运行用户自选模型（BYOK）的 Agent，每根 K 线收盘决策并写每日复盘，推理、开仓论点、失效条件与交易后复盘全站公开；同时提供回测、三条量化策略模拟、统一保证金账本、排行榜与研究工作台。仅代币级实时唤醒流与原始工具回执对非所有者隐藏。资金全为模拟，定位为娱乐用途而非投资建议。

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

- BYOK AI Trader：每根 K 线收盘唤醒决策，决策时间线与复盘公开
- 自建模拟器使用实时 Binance/Polymarket 价格、资金费率与 1-150x 杠杆规则
- Agent Harness 含 5 个独立 LLM 调用点（ReAct trader/chat 等）
- 回测引擎、walk-forward 评估与 FIBO/SQZMOM/TURTLE 量化策略模拟

## 适用场景

- 观察自己的 LLM 模型在实时行情下的交易推理过程
- 在同一账本规则下对比 AI、量化策略与人工模拟交易
- 用回测与手动复盘评估策略表现

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L34: WhatIfIBought is a live arena for LLM trading agents. Plug in your own model and key, and it trades live market dat
> L60: - **AI Trader Arena**: up to 3 traders per user, each on the endpoint you pick for it (BYOK, your own model and key
> L137: |**trader agent**|ReAct loop|20|✓ max 12 calls|Every candle close / volatility alert / position event / watch cond

## 星数曲线

```mermaid
xychart-beta
    title "mamawai/wtfibought 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-09"]
    y-axis "stars" 142 --> 152
    line [143, 144, 145, 146, 147, 150, 151, 151]
```

2026-11-10 143 → 2026-12-09 151（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e727614ae5ad` · [字段定义](../../DATASET.md)*
