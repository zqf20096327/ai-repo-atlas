# mamawai/wtfibought

⭐ 154 · Java · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/mamawai/wtfibought) · [官网](https://intro.wtfibought.com) · 个人维护 · 中文 README

**LLM 交易 Agent 实盘模拟竞技场：虚拟资金公开推理全过程**

基于 Spring Boot 三进程架构（feed/sim/agent）的交易模拟平台：接入 Binance 与 Polymarket 实时行情（代币化美股、加密现货/永续、商品、BTC 5 分钟预测），人与 AI 在同一账本规则下用虚拟资金交易。核心是 AI Trader：用户自带模型与 API key（BYOK），每根 K 线收盘唤醒做决策（ReAct 循环、单次最多 16 次模型调用），每日更新记忆；推理、开仓论点、撤销条件与经验提醒公开可见。另有回测、三种量化策略、研究工作台与排行榜。全部资金为模拟，非投资建议。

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

- AI Trader BYOK：用户自带模型与 key，K 线收盘唤醒决策，每日记忆更新
- 六个独立 LLM 调用点（trader/memory/chat/指令写作/复盘教练/行为报告），各自定义工具与停止条件
- 自建模拟器跑实时 Binance/Polymarket 数据：真实价格、资金费率与 1-150x 杠杆层级
- 统一保证金账本：44 类业务标签的完整账本记录，与量化策略、人类交易同规则对账

## 适用场景

- 观察 LLM Agent 在真实行情下如何决策与复盘
- 回测与 walk-forward 评估量化策略
- 在同一账本下对比 AI、量化策略与人工交易表现
- 自带模型和 key 搭建个人模拟交易 Agent

## 场景标签

`金融量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L34: WhatIfIBought is a live arena for LLM trading agents. Plug in your own model and key, and it trades live market dat
> L49: - **AI Trader**: your model and key; it trades on its own and updates its memory daily. Reasoning, theses, invalida
> L137: |**trader agent**|ReAct loop|26|✓ max 16 calls|Every candle close / volatility alert / position event / watch cond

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `cfdfaf481049` · [字段定义](../../DATASET.md)*
