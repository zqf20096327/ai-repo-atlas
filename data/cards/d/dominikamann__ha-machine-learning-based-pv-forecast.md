# dominikamann/ha-machine-learning-based-pv-forecast

⭐ 15 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dominikamann/ha-machine-learning-based-pv-forecast) · 个人维护

**让 Home Assistant 用自家历史学习光伏发电预测的集成**

Home Assistant 集成：读取用户已有的产量传感器历史（recorder 长期统计），结合 Open-Meteo 多个气象模型（DWD ICON、ECMWF、NOAA GFS 等）数据，为每个电厂训练直方图梯度提升分位数模型，输出 30 分钟至 72 小时、P10/P50/P90 三档的发电预测。无需倾角、方位角、kWp 参数或 API key。每夜做误差校正，每周日重训并按提升门槛切换模型变体；预测可接入 Energy dashboard 并提供 evcc 端点。依赖 HA 2025.3+，最低依赖为 scipy。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐电厂训练分位数梯度提升模型，输出 P10/P50/P90 三档预测
- 每夜误差归档与短期实况修正，每周日重训四种模型变体并按提升门槛切换
- 预测可显示在 Home Assistant Energy dashboard 并提供 evcc 端点
- 无需倾角/方位角/kWp 参数与 API key，仅依赖 scipy

## 适用场景

- 为家用光伏系统生成未来 72 小时的发电预测
- 把预测接入 Home Assistant Energy dashboard 的太阳能面板来源
- 通过 evcc 端点为充电调度提供发电预测数据
- 评估历史预测误差并观察模型随数据积累的改进

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: **A PV forecast for Home Assistant that learns from your own history: no tilt, no azimuth, no kWp,
> L25: - Forecasts for the **next 30 minutes, next hour, next 6 hours, today, today remaining, tomorrow and
> L61: - **Model**: histogram gradient boosting per plant with quantile outputs (P10/P50/P90); recent

## 星数曲线

```mermaid
xychart-beta
    title "dominikamann/ha-machine-learning-based-pv-forecast 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-31", "2027-01-02"]
    y-axis "stars" 11 --> 16
    line [12, 13, 15, 15]
```

2026-12-03 12 → 2027-01-02 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c69cec03b8ca` · [字段定义](../../DATASET.md)*
