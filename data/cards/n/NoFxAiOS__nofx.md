# NoFxAiOS/nofx

⭐ 13,476 · Go · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/NoFxAiOS/nofx) · [官网](https://vergex.trade/explore) · 组织维护 · 中文 README

**本地自托管的 AI 交易终端：规划并执行多市场交易**

NOFX 是用户在自己机器上运行的开源交易系统，覆盖美股、大宗商品、外汇与加密市场。提供两种工作方式：Frontier 在图表与对话中生成市价/限价/加权阶梯/TWAP 入场计划，用户审核后手动批准下单；Autopilot 配置模型、交易所账户与策略后持续运行并自动下单。AI 模型与付费数据通过 Claw402 通道访问，费用以 Base 链上的 USDC 结算，与交易资金分离。支持 Binance、Hyperliquid、OKX、Bitget 等交易所，凭据本地加密存储，凭据不进入模型提示词。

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

- Frontier 模式：生成入场计划并在图表上比对，需用户逐笔批准执行
- Autopilot 模式：持续读取行情、决策并通过交易所运行时路由订单
- 接入 Binance/Hyperliquid/OKX/Bitget 等 9 家交易所适配器
- Docker 一键安装脚本，凭据加密存储于本地

## 适用场景

- 在图表与对话辅助下审核并执行加密货币交易
- 配置策略让 AI 交易员持续自动运行
- 本地部署自托管交易系统，交易资金与 AI 费用分离管理

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L20: NOFX is an open-source trading system you run on your own machine. Use **Frontier** to work through a trade with AI
> L60: For strategies you want to run continuously, configure a trader with a model, exchange account and strategy. Autopi
> L75: 2. **Set up AI in Config.** Choose a model. With Claw402, create or import an AI fee wallet, save its private key a

## 星数曲线

```mermaid
xychart-beta
    title "NoFxAiOS/nofx 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13320 --> 13490
    line [13334, 13342, 13352, 13356, 13357, 13362, 13364, 13371, 13374, 13379, 13384, 13392, 13395, 13410, 13412, 13416, 13422, 13424, 13422, 13428, 13439, 13440, 13444, 13451, 13461, 13465, 13476]
```

2026-11-25 13,334 → 2026-12-24 13,476（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d2f7cd87313b` · [字段定义](../../DATASET.md)*
