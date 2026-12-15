# Zara-Toorox/Solar-Forecast-ML

⭐ 319 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/Zara-Toorox/Solar-Forecast-ML) · [官网](https://solarforecastml.com/en/) · 个人维护

**Home Assistant 本地光伏发电预测集成，全程隐私**

运行在 Home Assistant 内的光伏发电预测集成：使用本地注意力 Transformer（Hubble）在用户自身硬件上训练和推理，结合太阳能物理、天气数据、系统几何与实测功率传感器，生成未来 72 小时的逐时发电预测，并报告准确率与偏差。要求直流功率传感器和系统参数（kWp、朝向、倾角），不含直流功率读数的系统不可用。可选 STATS 等伴随模块提供界面、仪表盘卡片与能源管理。代码部分经 PyArmor 保护，许可为专有非商业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Attention Transformer，在 Home Assistant 硬件内训练与预测，不依赖 TensorFlow/PyTorch
- 基于多年天气与气候数据的预训练模型，再学习用户自有光伏系统
- 预测质量可度量：准确率、偏差、可用数据天数、长期趋势
- 伴随模块提供 STATS 界面、六种仪表盘卡片与 Kepler 能源管理

## 适用场景

- 在自己的 Home Assistant 上获得不外传数据的光伏发电预测
- 根据预测进行电池智能充电与能源调度
- 评估自家光伏系统的遮挡与逆变器限功率影响

## 场景标签

 · 领域:智能家居/能源管理

## 证据(README 行号)

> L5:  The first and only Home Assistant integration that forecasts solar production with a local AI — a transformer with 
> L35: Solar Forecast ML runs a complete local AI stack inside Home Assistant. It trains on your measurements, corrects it
> L105: |**The forecast**|Hourly for 72 hours, learned from your roof: shading, local weather, panel groups — and forecast

## 星数曲线

```mermaid
xychart-beta
    title "Zara-Toorox/Solar-Forecast-ML 星数(近 5 点)"
    x-axis ["2026-11-16", "2026-11-20", "2026-11-21", "2026-12-04", "2026-12-15"]
    y-axis "stars" 317 --> 320
    line [318, 319, 318, 319, 319]
```

2026-11-16 318 → 2026-12-15 319（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `229bf5a45785` · [字段定义](../../DATASET.md)*
