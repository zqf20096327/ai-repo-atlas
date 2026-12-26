# alkalescent/hyperdrive

⭐ 161 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/alkalescent/hyperdrive) · [官网](https://Algotrade.io) · 个人维护

**面向量化交易者的 ML 数据采集与策略回测库**

供 Algotrade.io 使用的算法交易 Python 库，需 Python 3.11+，MIT 许可。功能覆盖：从 Polygon、Robinhood、BLS 聚合市场数据并经 S3 存储历史数据；用 vectorbt 做策略回测；用 AutoGluon 训练模型做机器学习预测；支持在 Binance、Alpaca、Kraken 下单执行；提供 GitHub Actions 数据更新工作流。API key 与 secrets 通过环境变量传入。部分模型代码仍为闭源，仅开放 History 模块中的 Historian 类作参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Polygon、Robinhood、BLS 聚合 OHLC/盘中/分红/拆分/失业率数据
- S3 云存储历史数据与 GitHub Actions 自动化数据更新
- vectorbt 策略回测与 AutoGluon 机器学习预测
- Binance、Alpaca、Kraken 交易所下单执行

## 适用场景

- 采集并存储股票 OHLC、盘中、分红等历史市场数据
- 用机器学习模型做量化预测研究
- 回测交易策略后通过交易所 API 执行订单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: **_hyperdrive_** is an algorithmic trading library that powers quant research firm **Algotrade.io**.
> L22: - **AI/ML**: Machine learning predictions with AutoGluon
> L109: Much of this code is still closed-source, but you can take a look at the `Historian` class in the `History` module

## 星数曲线

```mermaid
xychart-beta
    title "alkalescent/hyperdrive 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 160 --> 163
    line [162, 161, 161]
```

2026-11-27 162 → 2026-12-26 161（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `31f798f1ebe6` · [字段定义](../../DATASET.md)*
