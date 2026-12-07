# asavinov/intelligent-trading-bot

⭐ 1,911 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/asavinov/intelligent-trading-bot) · [官网](https://t.me/intelligent_trading_signals) · 个人维护

**给交易者的 ML 时间序列预测与自动交易信号框架**

基于机器学习与特征工程的通用时间序列预测框架，主要面向加密货币等交易场景：离线（批处理）模式完成数据下载、合并、特征生成、标签生成、模型训练与预测；在线服务模式定期拉取最新数据、计算特征并输出信号或执行真实交易。特征以 Python 函数形式定义并构成 DAG，离线/在线两模式共享同一套定义。提供 walk-forward 回测脚本评估交易表现。模型需以历史数据训练，超参数调优未在框架内支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线/在线双模式分离，特征定义在两模式间保持一致
- 特征工程层以列导向 DAG 组织派生特征（含技术指标与自定义函数）
- 支持 walk-forward 回测：定期重训模型后在未见数据上评估交易表现
- 输入/输出适配器机制，可对接 Telegram、API、数据库或真实交易执行

## 适用场景

- 为 BTCUSDT 等交易对训练预测模型并生成交易信号
- 在历史数据上回测整套交易策略的表现
- 搭建定期拉取数据并自动执行交易的在线服务
- 将预测信号推送到 Telegram 频道或数据库等外部系统

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L21: The aim of the project is to develop a generic forecasting framework that combines machine learning (ML) and featur
> L41: - A *trading service* for online mode that uses a configuration file to regularly retrieve data updates, perform an
> L82: - **Train prediction models.** The purpose of this step is to analyze historic data and produce ML models as output

## 星数曲线

```mermaid
xychart-beta
    title "asavinov/intelligent-trading-bot 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1883 --> 1913
    line [1885, 1893, 1897, 1898, 1901, 1902, 1903, 1905, 1906, 1907, 1905, 1907, 1906, 1908, 1910, 1911, 1911]
```

2026-11-07 1,885 → 2026-12-07 1,911（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e699dcf697bb` · [字段定义](../../DATASET.md)*
