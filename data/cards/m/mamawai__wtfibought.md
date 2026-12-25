# mamawai/wtfibought

⭐ 154 · Java · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/mamawai/wtfibought) · [官网](https://intro.wtfibought.com) · 个人维护 · 中文 README

**让 LLM 代理用虚拟资金交易真实行情、推理全程公开的竞技场**

基于 Java/Spring Boot 后端与 React 前端的交易模拟平台：接入 Binance 实时行情与成交数据，用户自带模型与 API key 创建最多 3 个 AI 交易者，在每根 1 小时或 4 小时 K 线收盘时决策开平仓，其思考、工具调用、交易理由与复盘全部公开可读。仅资金与撮合为模拟，价格、清算、资金费率遵循币安规则；人类手动交易与量化策略在同一数据与规则下可对比。自托管需 JDK 25、Maven、Node、PostgreSQL 与 Redis 五个组件，网络需可达币安 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 交易者的每轮思考、工具调用与交易后复盘公开可读
- 订单统一经 wiib-sim 撮合引擎校验，与人类订单规则一致
- 支持加密货币现货与永续、代币化美股等品种，杠杆最高 150x
- 提供回测回放、AI 市场问答、量化策略实盘展示与排行榜

## 适用场景

- 让自选模型在真实行情下用虚拟资金跑 AI 交易者并公开其推理
- 将 AI 交易者与自己的手动交易、量化策略同场对比
- 在历史 K 线上回测和回放策略并得到 AI 教练点评

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L34: A trading simulator where language models trade on their own, in full view. Plug in your own model and key. It watc
> L128: |wiib-agent|AI traders, AI chat, quant strategies|
> L142: Tech stack: Java 25 (virtual threads), Spring Boot 4.2, Spring AI 2.1 (the model-and-tools loop is our own), Postg

## 星数曲线

```mermaid
xychart-beta
    title "mamawai/wtfibought 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-18", "2026-12-23", "2026-12-25"]
    y-axis "stars" 145 --> 155
    line [146, 147, 150, 151, 152, 153, 154, 154]
```

2026-11-26 146 → 2026-12-25 154（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `50347a1d7fde` · [字段定义](../../DATASET.md)*
