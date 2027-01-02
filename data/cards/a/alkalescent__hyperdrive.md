# alkalescent/hyperdrive

⭐ 161 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/alkalescent/hyperdrive) · [官网](https://Algotrade.io) · 个人维护

**面向量化研究者的算法交易 Python 库：数据采集、回测与 ML 预测**

为量化研究公司 Algotrade.io 提供支撑的算法交易库，定位区别于回测框架，专注于数据采集与量化研究。功能包括聚合 Polygon、Alpaca、BLS 等市场数据，计算新闻情绪、SEC 文件与 Wikipedia 页面浏览量指标（保证不使用未来数据），通过 S3 存储历史数据，配合 vectorbt 做策略回测，用 AutoGluon 生成机器学习预测，并支持在 Binance、Alpaca、Kraken 下单。提供 PyPI 安装与多个可选 extras（trade/backtest/ml/news 等），核心建模部分代码仍为闭源。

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

- 多源市场数据采集（Polygon/Alpaca/SEC/Wikipedia 等）与 S3 云存储
- 无未来数据泄露的情绪指标与新闻评分模型（固定开源模型）
- AutoGluon 机器学习预测与 vectorbt 策略回测
- 支持 Binance、Alpaca、Kraken 交易所下单执行

## 适用场景

- 采集并存储股票与加密货币的历史行情数据
- 在回测框架中测试交易策略并分析指标
- 为新闻与 SEC 文件生成情绪评分辅助研究
- 通过交易所 API 执行交易订单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: **_hyperdrive_** is an algorithmic trading library that powers quant research firm **Algotrade.io**.
> L23: - **AI/ML**: Machine learning predictions with AutoGluon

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3e2f2b62cdbb` · [字段定义](../../DATASET.md)*
