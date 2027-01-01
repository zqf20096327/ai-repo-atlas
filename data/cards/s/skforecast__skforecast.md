# skforecast/skforecast

⭐ 1,562 · Python · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/skforecast/skforecast) · [官网](https://skforecast.org) · 组织维护

**时间序列预测 Python 库：统一 API 使用 ML/统计/基础模型**

skforecast 是一个 Python 时间序列预测库，支持任意兼容 scikit-learn API 的回归器（LightGBM、XGBoost、CatBoost）与 Keras 深度学习模型、ARIMA/SARIMAX/ETS 等统计模型，以及 Chronos-3、TimesFM 等零样本基础模型。所有预测器共享统一的训练、预测、调参、回测 API，提供概率预测、多序列全局建模、特征工程、漂移检测等功能。经 pip/conda 安装，由 Sovereign Tech Fund 等资助，被 110+ 篇科学出版物引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 覆盖 ML 回归器、统计模型、零样本基础模型与 RNN/LSTM
- 回测支持 refits、gaps、固定/扩展窗口等生产场景
- 概率预测：bootstrapping、conformal prediction、分位数，用 CRPS 评估
- 提供 MCP server 与 Claude Code 插件等 AI 辅助编码工具链

## 适用场景

- 为单条或多条时间序列构建预测模型并做超参调优
- 用回测评估模型上线后的真实表现
- 零样本直接使用 Chronos-3 等预训练模型做预测
- 通过自然语言助手生成预测脚本与回测指标

## 场景标签

 · 领域:数据科学/机器学习

## 证据(README 行号)

> L12: **Time series forecasting, from prototype to production.** Skforecast is a Python library for time series forecasti
> L48: - **Machine learning**: any scikit-learn compatible regressor, such as LightGBM, XGBoost or CatBoost, with lags, ro

## 星数曲线

```mermaid
xychart-beta
    title "skforecast/skforecast 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1550 --> 1563
    line [1551, 1552, 1554, 1556, 1555, 1556, 1557, 1559, 1560, 1561, 1562]
```

2026-12-02 1,551 → 2027-01-01 1,562（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c717b7345705` · [字段定义](../../DATASET.md)*
