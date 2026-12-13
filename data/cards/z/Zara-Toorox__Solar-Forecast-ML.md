# Zara-Toorox/Solar-Forecast-ML

⭐ 319 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/Zara-Toorox/Solar-Forecast-ML) · [官网](https://solarforecastml.com/en/) · 个人维护

**给 Home Assistant 用户的本地 AI 光伏发电预测集成**

在 Home Assistant 内本地运行的太阳能发电预测集成：用带注意力机制的 Transformer 在用户自有硬件上训练，结合天气数据、系统几何与自测功率数据，生成未来 72 小时逐小时发电预测并发布为 HA 传感器，无需云 AI 服务或上传数据。要求 DC 功率传感器与系统参数配置，支持 x86_64/ARM/树莓派。可选 STATS 等伴随模块提供界面、仪表卡片与能量管理；部分代码经 PyArmor 保护，许可为专有非商业。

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

- 本地 Transformer 注意力模型在 HA 硬件上训练与预测，不依赖 TensorFlow/PyTorch
- 基于多年气象气候数据预训练，再学习用户自有系统的遮荫与逆变器限制
- 生成 72 小时逐小时预测并给出准确率、偏差等质量指标
- 伴随模块提供 STATS 界面、六张仪表卡片与 Kepler 能量分配

## 适用场景

- 预测自家屋顶光伏未来三天逐小时发电量
- 根据电价与预测安排电池充电时机
- 在本地界面查看能量流与预测准确率

## 场景标签

 · 领域:智能家居/能源管理

## 证据(README 行号)

> L35: Solar Forecast ML runs a complete local AI stack inside Home Assistant. It trains on your measurements, corrects it
> L50: Solar Forecast ML builds a **digital twin of your system** instead: solar physics, weather data, your system geomet
> L105: |**The forecast**|Hourly for 72 hours, learned from your roof: shading, local weather, panel groups — and forecast

## 星数曲线

```mermaid
xychart-beta
    title "Zara-Toorox/Solar-Forecast-ML 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-20", "2026-11-21", "2026-12-04", "2026-12-13"]
    y-axis "stars" 317 --> 320
    line [318, 319, 318, 319, 319]
```

2026-11-14 318 → 2026-12-13 319（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e38c56fdb542` · [字段定义](../../DATASET.md)*
