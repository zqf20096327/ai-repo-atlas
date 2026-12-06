# asavinov/intelligent-trading-bot

⭐ 1,911 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/asavinov/intelligent-trading-bot) · [官网](https://t.me/intelligent_trading_signals) · 个人维护

**基于机器学习与特征工程的加密货币自动交易信号机器人**

通用时序预测框架，结合机器学习与特征工程生成交易信号并执行交易。提供离线/在线双模式：离线模式通过脚本流水线下载数据、合并、生成特征与标签、训练 ML 模型；在线模式通过交易服务定期拉取数据更新、生成预测信号并可执行真实交易。支持可扩展的派生特征定义（DAG 结构）、多种交易频率、回测脚本，输出可发送至 Telegram、API 端点、数据库等。数据源目前仅支持 Binance 与 Yahoo。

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

- 离线批量训练与在线流式预测双模式，工件仅定义一次
- 可扩展特征工程层，特征形成 DAG，支持 talib/tsfresh 等生成器
- 支持 1 分钟到日级等多种交易频率与 walk-forward 回测
- 输出适配器可将信号发送至 Telegram/API/数据库/交易系统

## 适用场景

- 训练模型并生成 BTC 等加密货币的买卖信号
- 对接 Binance/Yahoo 历史数据做回测与策略评估
- 搭建定时拉取数据并推送信号到 Telegram 的信号服务

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: The aim of the project is to develop a generic forecasting framework that combines machine learning (ML) and featur
> L127: This script is needed only in batch (offline) mode and its purpose is to analyze historic data and produce ML mode

## 星数曲线

```mermaid
xychart-beta
    title "asavinov/intelligent-trading-bot 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1883 --> 1913
    line [1885, 1893, 1897, 1898, 1901, 1902, 1903, 1905, 1906, 1907, 1905, 1907, 1906, 1908, 1910, 1911]
```

2026-11-06 1,885 → 2026-12-06 1,911（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `5f482bc522e9` · [字段定义](../../DATASET.md)*
