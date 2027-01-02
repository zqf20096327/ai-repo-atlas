# alkalescent/hyperdrive

⭐ 161 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/alkalescent/hyperdrive) · [官网](https://Algotrade.io) · 个人维护

**用机器学习做算法交易的 Python 量化研究库**

hyperdrive 是一个 Python 算法交易库，供量化研究团队 Algotrade.io 使用，定位偏向数据采集与量化研究而非通用回测。功能包括：聚合 Polygon、Alpaca、BLS 的市场数据并存入 S3；用 AutoGluon 做机器学习预测；用 vectorbt 回测策略；通过 Binance、Alpaca、Kraken 下单执行。需要各服务的 API key 作为前置条件；模型创建部分代码仍为闭源，示例回测信号使用事后价格，其收益不代表预测。MIT 许可，依赖 vectorbt（带 Commons Clause）等各自许可。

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

- 聚合 Polygon、Alpaca、BLS 市场数据，S3 历史数据存储
- AutoGluon 机器学习预测与 vectorbt 策略回测
- 支持在 Binance、Alpaca、Kraken 下单
- GitHub Actions 自动化数据更新工作流

## 适用场景

- 采集 OHLC、日内、分红、拆分等历史行情数据
- 用 AutoGluon 训练市场预测模型
- 回测交易策略并评估收益指标
- 通过交易所 API 下单执行订单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: **_hyperdrive_** is an algorithmic trading library that powers quant research firm **Algotrade.io**.
> L19: - **Data Collection**: Aggregate market data from Polygon, Alpaca, and BLS
> L22: - **AI/ML**: Machine learning predictions with AutoGluon

## 星数曲线

```mermaid
xychart-beta
    title "alkalescent/hyperdrive 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 160 --> 162
    line [161, 161]
```

2026-12-04 161 → 2027-01-02 161（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b4c957333b60` · [字段定义](../../DATASET.md)*
