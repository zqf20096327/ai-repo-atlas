# Nixtla/statsforecast

⭐ 5,046 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Nixtla/statsforecast) · [官网](https://nixtlaverse.nixtla.io/statsforecast) · 组织维护

**单变量时间序列预测库：提供统计与计量经济学模型**

面向生产环境与基准测试的单变量时间序列预测 Python 库，提供 AutoARIMA、AutoETS、AutoCES、Theta 等自动建模工具，以及 ARIMA 家族、指数平滑、GARCH/ARCH、多季节性、稀疏/间歇需求与基线模型等模型集合；支持概率预测、置信区间、外生变量与异常检测，兼容 Spark、Dask、Ray 分布式执行，并采用 sklearn 风格的 .fit/.predict 接口。通过 pip 或 conda 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动预测工具（AutoARIMA/AutoETS/AutoCES/Theta 等）自动搜索参数并选模型
- 概率预测、置信区间与外生变量支持
- 兼容 Spark、Dask、Ray 分布式执行
- 包含 GARCH/ARCH、间歇需求、基线等多类模型

## 适用场景

- 对大量时间序列做生产环境预测
- 为预测任务建立基准模型并评估
- 检测时间序列异常
- 处理带多重季节性或间歇性需求的数据

## 场景标签

 · 领域:时间序列预测/数据科学

## 证据(README 行号)

> L19: **StatsForecast** offers a collection of widely used univariate time series forecasting models, including automatic
> L58: * Fastest and most accurate implementations of `AutoARIMA`, `AutoETS`, `AutoCES`, `MSTL` and `Theta` in Python.

## 星数曲线

```mermaid
xychart-beta
    title "Nixtla/statsforecast 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4980 --> 5052
    line [4986, 4988, 4989, 4992, 4993, 5000, 5004, 5006, 5011, 5014, 5017, 5018, 5019, 5020, 5023, 5026, 5028, 5030, 5031, 5034, 5037, 5038, 5040, 5044, 5046]
```

2026-11-27 4,986 → 2026-12-26 5,046（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `9b3caf9b4def` · [字段定义](../../DATASET.md)*
