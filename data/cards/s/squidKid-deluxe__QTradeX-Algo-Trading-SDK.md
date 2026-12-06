# squidKid-deluxe/QTradeX-Algo-Trading-SDK

⭐ 92 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/squidKid-deluxe/QTradeX-Algo-Trading-SDK) · [官网](https://qtradex.litepresence.com) · 个人维护

**为加密交易者提供算法机器人设计、回测与参数优化 SDK**

Python 算法交易框架，面向加密市场：通过继承 BaseBot 编写自定义策略，用 qx.dispatch 对历史行情回测，支持 QPSO、LSGA 等优化算法调参并按机器人存储调优结果。数据源经 CCXT 覆盖 100+ 中心化/去中心化交易所，亦可经 DexPaprika 回测 30+ 条链上的 DEX 池数据（无需 API key）。指标封装自 Tulip，内置磁盘缓存，README 称 Ryzen 5600x 上每日线三年数据每秒可跑 200+ 次回测。许可为 WTFPL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 继承 BaseBot 编写自定义策略，模块化不锁定架构
- CCXT 接入 100+ 交易所行情，DexPaprika 支持 30+ 链的 DEX 池数据
- QPSO/LSGA 等参数优化引擎，调优结果存于 tunes/
- ROI、Sortino、Win Rate 等多项绩效指标评估

## 适用场景

- 在部署前用历史行情回测并调优加密交易策略
- 跨 100+ 交易所拉取 K 线数据做量化研究
- 在树莓派等低配设备上运行快速回测
- 回测链上 DEX 池的历史行情

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L11: **QTradeX** is a lightning-fast Python framework for designing, backtesting, and deploying algorithmic trading bots
> L29: - **Optimization**: Use QPSO, LSGA, or others to fine-tune parameters

## 星数曲线

```mermaid
xychart-beta
    title "squidKid-deluxe/QTradeX-Algo-Trading-SDK 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-12-06"]
    y-axis "stars" 88 --> 93
    line [89, 91, 92, 92]
```

2026-11-06 89 → 2026-12-06 92（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `4a20d25e18fc` · [字段定义](../../DATASET.md)*
