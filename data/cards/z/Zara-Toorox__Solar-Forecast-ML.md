# Zara-Toorox/Solar-Forecast-ML

⭐ 319 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Zara-Toorox/Solar-Forecast-ML) · [官网](https://solarforecastml.com/en/) · 个人维护

**Home Assistant 光伏发电量的本地 AI 预测集成**

以 Home Assistant 集成（HACS 安装）形式提供的光伏发电预测：在用户自有硬件上运行带注意力机制的 Transformer 模型，基于自身传感器数据训练，输出未来 72 小时的逐时发电预测，每日重算。构建屋顶系统的数字孪生：结合太阳物理、天气数据、系统几何与实测数据。可选配套模块 STATS 提供独立界面与 6 张仪表盘卡片，Kepler/Hubble 承担能源管理与解释。要求直流功率传感器、HA 2026.3.0 以上；部分代码以 PyArmor 保护，许可为非商业专有。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Transformer（attention）模型逐时预测未来 72 小时光伏发电，基于用户自身数据训练
- 完全本地运行：无云 AI、无遥测，数据不出 Home Assistant
- 模型在多年天气气候数据上预训练，可学习遮挡、逆变器限幅等
- 可选 STATS 模块提供桌面/移动界面与 6 张内置仪表盘卡片

## 适用场景

- 在 Home Assistant 中获得针对自家屋顶的逐时光伏发电预测
- 结合动态电价做电池智能充电安排
- 通过 Hubble 伴侣用自然语言了解当日能源状况与预测精度

## 场景标签

 · 领域:智能家居/能源管理

## 证据(README 行号)

> L5:  The first and only Home Assistant integration that forecasts solar production with a local AI — a transformer with 
> L41: - **A local AI that forecasts solar production.** Other solar integrations either query a cloud service or apply a 
> L97: Two local AI stacks carry the system: **Hubble** for the solar forecast and the energy companion that explains it, 

## 星数曲线

```mermaid
xychart-beta
    title "Zara-Toorox/Solar-Forecast-ML 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-21", "2026-12-04", "2026-12-07"]
    y-axis "stars" 304 --> 320
    line [305, 315, 317, 318, 319, 318, 319, 319]
```

2026-11-07 305 → 2026-12-07 319（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `164bde9f597e` · [字段定义](../../DATASET.md)*
