# Zara-Toorox/Solar-Forecast-ML

⭐ 319 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Zara-Toorox/Solar-Forecast-ML) · [官网](https://solarforecastml.com/en/) · 个人维护

**本地 AI 光伏发电预测的 Home Assistant 集成**

运行在 Home Assistant 内的光伏发电预测集成，使用本地注意力 Transformer 模型，无需云 AI 服务。系统基于多年度天气与气候数据预训练，再在用户自身传感器测量上持续学习，构建发电数字孪生，生成 72 小时逐小时预测并度量预测质量。要求直流功率传感器、系统几何参数及 Home Assistant 2026.3.0+。通过 HACS 安装；可选 STATS 伴侣模块提供界面与仪表卡片（部分为付费功能），核心代码以 PyArmor 保护，许可为专有非商业。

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

- 本地 Attention Transformer，在用户硬件上训练与推理，不经 TensorFlow/PyTorch
- 基于多年度天气气候数据预训练，再学习用户自身安装特征（阴影、逆变器限幅）
- 72 小时逐小时预测，每日重算并输出准确率与偏差度量
- 数据完全本地：无遥测、无云训练，模型权重本地加密存储

## 适用场景

- 在 Home Assistant 中获取本屋顶的 72 小时逐时光伏发电预测
- 配合电池做低价时段智能充电与太阳能预留
- 本地化分析家庭能耗、成本与回本周期
- 为热泵、储能与壁挂充电桩获得本地计算的用电建议

## 场景标签

 · 领域:智能家居/能源管理

## 证据(README 行号)

> L5:  The first and only Home Assistant integration that forecasts solar production with a local AI — a transformer with 
> L42: - **A transformer with attention, inside Home Assistant.** Not a call to a remote model — the architecture itself r
> L50: Solar Forecast ML builds a **digital twin of your system** instead: solar physics, weather data, your system geomet

## 星数曲线

```mermaid
xychart-beta
    title "Zara-Toorox/Solar-Forecast-ML 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-21", "2026-12-04", "2026-12-05"]
    y-axis "stars" 304 --> 320
    line [313, 305, 315, 317, 318, 319, 318, 319, 319]
```

2026-11-02 313 → 2026-12-05 319（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c410730d8429` · [字段定义](../../DATASET.md)*
