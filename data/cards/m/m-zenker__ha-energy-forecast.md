# m-zenker/ha-energy-forecast

⭐ 22 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/m-zenker/ha-energy-forecast) · 个人维护

**为 Home Assistant 用户预测未来 48 小时家庭用电量**

以 AppDaemon 应用形式部署的 Home Assistant 用电预测系统：用两阶段机器学习模型（LightGBM，可回退 scikit-learn GBR）训练用户自有的电表历史数据与本地天气，每小时更新 48 小时逐时预测并给出校准预测区间。机制包括日用电模式聚类、SHAP 特征重要性解释、异常用电检测、EV 充电剥离、热泵/热水物理特征，以及不改实时基线的 What-If 场景 API。限制：需要总增量型 kWh 传感器、Home Assistant 2023.x+ 与 AppDaemon 4.x，首次训练需至少 48 小时历史数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于自有历史数据的两阶段 48 小时逐时预测，每小时更新并带校准预测区间
- LightGBM 训练并自动回退 scikit-learn GBR，支持 armv7 Raspberry Pi
- SHAP 特征重要性、滚动 MAE 与异常用电二元传感器
- What-If 场景 API 与日用电模式聚类（可选 MQTT Discovery 注册实体）

## 适用场景

- 规划电动车充电时段，避免电费超支
- 在开始一天前掌握家庭整体用电量
- 排查异常高耗电时段并解释预测驱动因素
- 评估某时段启动洗碗机等电器对用电预测的影响

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: Plan EV charging, avoid bill surprises, and know your daily energy use before the day starts — using a two-stage mac
> L10: > **Note:** Designed for Home Assistant power users with a smart meter (`total_increasing` kWh sensor). Requires Ho
> L78: - **48-hour hourly forecast** — trained on your own consumption history, not generic averages

## 星数曲线

```mermaid
xychart-beta
    title "m-zenker/ha-energy-forecast 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-31"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-01 21 → 2026-12-31 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `afe4324c0f00` · [字段定义](../../DATASET.md)*
