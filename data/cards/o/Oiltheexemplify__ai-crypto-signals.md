# Oiltheexemplify/ai-crypto-signals

⭐ 171 · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Oiltheexemplify/ai-crypto-signals) · 个人维护

**给加密交易者生成带置信度评分的本地模型交易信号**

面向 Windows 的桌面应用与 Telegram bot，读取价格、成交量与订单簿数据，本地运行小型模型，对 BTC、ETH、SOL 及前 30 山寨币输出入场价、止盈与止损信号，每条附 0-100 置信度评分、时间框架（15m/1h/4h）与理由。模型综合趋势、动量、量能三输入，条件不满足时不出信号。默认不下单，无自动交易；看信号无需 API key，仅持仓跟踪需只读 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型生成入场/止盈/止损信号，每条附置信度评分与理由
- 支持桌面提醒与 Telegram bot 两种推送渠道
- 内置近 6 个月回测面板与基于风险的仓位计算器
- 模型本地运行，无需云端与订阅

## 适用场景

- 接收 BTC/ETH 及主流山寨币的实时交易信号
- 用置信度评分过滤弱信号再决定是否交易
- 回测近半年信号表现并计算仓位大小

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: A Windows app and Telegram bot that sends trading signals for crypto. It reads price, volume and order book data, ru
> L92: The model runs locally. There is no server that decides for you and no hidden change between sessions.

## 星数曲线

```mermaid
xychart-beta
    title "Oiltheexemplify/ai-crypto-signals 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 170 --> 181
    line [180, 177, 176, 171, 171]
```

2026-12-06 180 → 2026-12-13 171（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `35065a946a07` · [字段定义](../../DATASET.md)*
