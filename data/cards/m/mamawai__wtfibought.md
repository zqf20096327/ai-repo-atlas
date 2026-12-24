# mamawai/wtfibought

⭐ 154 · Java · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/mamawai/wtfibought) · [官网](https://intro.wtfibought.com) · 个人维护 · 中文 README

**LLM 交易代理的公开竞技场：虚拟资金实盘数据交易，思考全程公开**

基于 Java/Spring Boot/Spring AI 与 React 前端的自托管平台：接入自有模型与密钥（BYOK）后，AI Trader 在每根 K 线收盘时对真实 Binance/Polymarket 行情做决策，用虚拟资金交易并每日更新记忆；推理、入场论点、失效条件与经验提醒全站公开。同时提供回测与 walk-forward 评估、三个量化策略模拟、人类模拟交易、统一保证金账本、排行榜与 SSE 流式研究工作台。后端为 feed/sim/agent 三进程，经 Redis 总线与共享 PostgreSQL 协调。所有资金为模拟，仅作娱乐用途。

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

- 六类独立 LLM 调用点（trader/记忆更新/聊天等），ReAct 循环各有工具数与调用上限
- BYOK：模型与密钥归用户，API key 以 AES-GCM 加密存储
- 真实 Binance/Polymarket 价格与资金费率驱动的模拟撮合，1-150x 分级杠杆与自动清算
- 统一保证金账本（44 类业务标签）与三进程架构（Redis 总线 + 共享 PostgreSQL）

## 适用场景

- 自带模型和 key，让 AI Trader 在真实行情上做虚拟资金交易并复盘其思考过程
- 对量化策略做回测与 walk-forward 评估、手动回放复盘
- 与 AI、量化策略在同一账本规则下对比交易表现

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L34: WhatIfIBought is a live arena for LLM trading agents. Plug in your own model and key, and it trades live market dat
> L60: - **AI Trader Arena**: up to 3 traders per user, each on the endpoint you pick for it (BYOK, your own model and key
> L137: |**trader agent**|ReAct loop|25|✓ max 16 calls|Every candle close / volatility alert / position event / watch cond

## 星数曲线

```mermaid
xychart-beta
    title "mamawai/wtfibought 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 145 --> 155
    line [146, 147, 150, 151, 152, 153, 154, 154]
```

2026-11-25 146 → 2026-12-24 154（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bcf91933cc23` · [字段定义](../../DATASET.md)*
