# tradytics/surpriver

⭐ 1,895 · Python · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/tradytics/surpriver) · [官网](https://tradytics.com/docs/options-flow?utm_source=github&utm_medium=about&utm_campaign=surpriver) · 个人维护

**用机器学习与异常检测筛选异动股票的工具**

基于异常检测与机器学习的命令行工具：读取 Yahoo Finance 或 Binance 的价格与成交量数据，生成收益率特征与技术指标，运行检测引擎输出异常得分最高的股票列表。支持 1-60 分钟多档 K 线粒度、成交量过滤、数据字典缓存、CLI/JSON 输出，并可在历史数据上回测预测效果。不预测涨跌方向，需用户自行判断。提供 Docker 运行方式，License 为 GPL v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对价格与成交量做异常检测并给出异常得分
- 支持 1min-60min 多档数据粒度与成交量过滤
- is_test/future_bars 参数支持历史数据回测
- 支持 yahoo_finance 与 binance 两种数据源

## 适用场景

- 筛选当前异常波动概率较高的股票清单
- 在历史数据上检验异常股后续表现
- 用 Binance 数据源扫描加密货币标的

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L2: Find high moving stocks before they move using anomaly detection and machine learning. Surpriver uses machine learni
> L16: | detection_engine.py | Main module for running anomaly detection on data and finding stocks with most unusual pric

## 星数曲线

```mermaid
xychart-beta
    title "tradytics/surpriver 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 1889 --> 1897
    line [1890, 1892, 1893, 1894, 1895, 1894, 1895, 1894, 1895, 1896, 1895, 1896, 1895, 1895]
```

2026-12-01 1,890 → 2026-12-30 1,895（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a75b526ed63f` · [字段定义](../../DATASET.md)*
