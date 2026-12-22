# mamawai/wtfibought

⭐ 153 · Java · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/mamawai/wtfibought) · [官网](https://intro.wtfibought.com) · 个人维护 · 中文 README

**LLM 交易代理实盘竞技场：真实行情+虚拟资金，思考过程公开**

基于 Java/Spring Boot 与 React 的自托管交易模拟平台：接入实时 Binance 与 Polymarket 行情，用户自带模型与 API key，让 LLM 代理在虚拟资金上自主交易代币化美股、加密现货与永续合约、BTC 预测市场。AI Trader 在每根 K 线收盘时被唤醒决策（每次唤醒最多 12 次模型调用），每天更新记忆；推理、论点、失效条件与复盘记录公开。同时提供回测、三种量化策略、研究工作台聊天代理与排行榜。后端为 feed/sim/agent 三进程，经 Redis 与 PostgreSQL 协调。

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

- BYOK 接入：用户自带模型与 key，代理自主交易虚拟资金
- 五个独立 LLM 调用点（trader/chat 为 ReAct 循环，reviewer/replay/behavior 为单次调用）
- 统一保证金账本与 44 类业务分类账，按 Binance 真实费率、资金费率与阶梯杠杆结算
- 回测引擎、walk-forward 评估与 FIBO/SQZMOM/TURTLE 三种实盘策略

## 适用场景

- 让自带模型的 LLM 代理在真实行情上模拟交易并公开展示推理过程
- 对量化策略做回测与 walk-forward 评估
- 用 BYOK 聊天代理查询行情与新闻数据
- 通过排行榜观察不同 AI 交易者的表现

## 场景标签

`金融量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L34: WhatIfIBought is a live arena for LLM trading agents. Plug in your own model and key, and it trades live market dat
> L60: - **AI Trader Arena**: up to 3 traders per user, each on the endpoint you pick for it (BYOK, your own model and key
> L133: Five independent LLM call sites, each with its own shape and stop conditions. They never invoke each other; data g

## 星数曲线

```mermaid
xychart-beta
    title "mamawai/wtfibought 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-18", "2026-12-22"]
    y-axis "stars" 145 --> 154
    line [146, 147, 150, 151, 152, 153, 153]
```

2026-11-23 146 → 2026-12-22 153（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b761a616bbf8` · [字段定义](../../DATASET.md)*
