# Nixtla/statsforecast

⭐ 5,063 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Nixtla/statsforecast) · [官网](https://nixtlaverse.nixtla.io/statsforecast) · 组织维护

**数据科学者的统计时序预测库：自动 ARIMA/ETS 等高效预测**

StatsForecast 提供一组广泛使用的单变量时间序列统计预测模型，包括自动 ARIMA、ETS、CES、Theta 与 MSTL，以及基准模型与 GARCH/ARCH、间歇性需求等模型族。开箱兼容 Spark、Dask、Ray 进行分布式计算，支持概率预测与置信区间、外生变量与静态协变量、异常检测，接口采用 sklearn 风格的 .fit/.predict。面向在生产环境做预测或基准测试的用户。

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

- 自动 ARIMA、ETS、CES、Theta、MSTL 等统计预测模型实现
- 兼容 Spark、Dask、Ray 的分布式拟合
- 概率预测、置信区间、外生变量与异常检测
- sklearn 风格 .fit/.predict 接口

## 适用场景

- 对大规模单变量时间序列批量预测
- 电力负荷、间歇性需求等业务场景预测
- 时序异常检测
- 为其他预测模型建立统计基准

## 场景标签

 · 领域:数据科学/时序预测

## 证据(README 行号)

> L19: **StatsForecast** offers a collection of widely used univariate time series forecasting models, including automatic
> L54: Current Python alternatives for statistical models are slow, inaccurate and don't scale well. So we created a libra

## 星数曲线

```mermaid
xychart-beta
    title "Nixtla/statsforecast 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 4985 --> 5070
    line [4992, 4993, 5000, 5004, 5006, 5011, 5014, 5017, 5018, 5019, 5020, 5023, 5026, 5028, 5030, 5031, 5034, 5037, 5038, 5040, 5044, 5046, 5049, 5058, 5063]
```

2026-12-01 4,992 → 2026-12-31 5,063（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ed04a13d429b` · [字段定义](../../DATASET.md)*
