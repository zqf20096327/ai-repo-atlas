# alkalescent/hyperdrive

⭐ 161 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/alkalescent/hyperdrive) · [官网](https://Algotrade.io) · 组织维护

**量化交易研究者：收集市场数据并做机器学习预测与回测**

Python 编写的算法交易库，为 Algotrade.io 量化研究提供支撑，区别于一般回测库，侧重点在数据采集与量化研究。机制上：从 Polygon、Alpaca、BLS 聚合行情与经济数据并存入 S3；用 AutoGluon 做机器学习预测；基于 vectorbt 回测策略；通过 Binance、Alpaca、Kraken 下单执行。注意点：模型创建部分的代码仍闭源，README 示例中的回测信号基于事后价格，其收益不构成预测。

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

- 从 Polygon、Alpaca、BLS 聚合市场数据并集成 S3 历史数据存储
- AutoGluon 机器学习预测与 vectorbt 策略回测
- 支持在 Binance、Alpaca、Kraken 上执行交易
- GitHub Actions 工作流自动化数据更新（CI/CD）

## 适用场景

- 采集股票 OHLC、股息、拆分与失业率等历史数据
- 训练机器学习模型生成交易预测
- 用 vectorbt 对交易策略做回测
- 通过交易所 API 程序化下单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: **_hyperdrive_** is an algorithmic trading library that powers quant research firm **Algotrade.io**.
> L22: - **AI/ML**: Machine learning predictions with AutoGluon

## 星数曲线

```mermaid
xychart-beta
    title "alkalescent/hyperdrive 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-31"]
    y-axis "stars" 160 --> 163
    line [162, 161, 161]
```

2026-12-02 162 → 2026-12-31 161（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `5e54cb02091a` · [字段定义](../../DATASET.md)*
