# m-zenker/ha-energy-forecast

⭐ 22 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/m-zenker/ha-energy-forecast) · 个人维护

**Home Assistant 电耗预测应用：基于自家用电数据预测 48 小时用电**

运行于 AppDaemon 的 Home Assistant 应用，用 LightGBM（无编译环境自动回退 scikit-learn GBR）在用户自有的电网购入电量历史与本地天气上训练，输出逐小时 48 小时预测及 80% 预测区间。机制包括两阶段模型（日模式聚类基线+小时级微调）、热泵/热水物理特征、SHAP 特征解释、异常用电检测、EV 充电剔除与 What-If 场景 API。要求智能电表 total_increasing kWh 传感器、HA 2023.x+ 与 AppDaemon 4.x；历史不足 48 小时需回填，2–4 周后精度提升。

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

- 两阶段模型：日模式聚类基线+基于实时天气与滞后特征的小时级微调
- LightGBM 主模型，armv7 树莓派自动回退 scikit-learn
- SHAP 特征重要性叙事与滚动 MAE 精度传感器
- What-If 场景 API：模拟在指定时段运行电器的电量增量

## 适用场景

- 提前规划电动车充电时段
- 预测每日电费、避免账单意外
- 检测家中异常用电（偏离预测超 σ）
- 评估晚上 22 点洗碗机的用电影响

## 场景标签

 · 领域:智能家居/能源管理

## 证据(README 行号)

> L8: Plan EV charging, avoid bill surprises, and know your daily energy use before the day starts — using a two-stage mac
> L13: - Trains entirely on *your* historical grid-import data — no generic model, no cloud dependency
> L78: - **48-hour hourly forecast** — trained on your own consumption history, not generic averages

## 星数曲线

```mermaid
xychart-beta
    title "m-zenker/ha-energy-forecast 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-24 21 → 2026-12-23 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c4b359e4669d` · [字段定义](../../DATASET.md)*
