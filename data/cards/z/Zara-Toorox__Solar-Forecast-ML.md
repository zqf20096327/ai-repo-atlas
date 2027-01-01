# Zara-Toorox/Solar-Forecast-ML

⭐ 324 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Zara-Toorox/Solar-Forecast-ML) · [官网](https://solarforecastml.com/en/) · 个人维护

**在 Home Assistant 本地运行的光伏发电预测集成**

面向 Home Assistant 用户的太阳能发电预测集成：内置注意力 Transformer 模型，在用户自己的硬件上训练并生成未来 72 小时的逐小时发电预测，结合系统几何、天气与实测数据构建电站数字孪生，并输出准确率等质量指标。全部计算本地完成，无云服务与外部 AI 调用。需要 DC 功率传感器，不支持交流耦合电池系统；部分模块用 PyArmor 保护，许可为专有非商业。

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

- 本地注意力 Transformer 在家庭硬件上训练与推理，无需 TensorFlow/PyTorch
- 模型以多年天气气候数据预训练，再学习用户自家电站
- 预测每小时重算，涵盖阴影、逆变器限功率与积雪雾霾等因素
- 通过 HACS 安装，以传感器形式发布预测到 Home Assistant

## 适用场景

- 为家庭光伏系统生成未来 72 小时的逐小时发电预测
- 在不联网上传数据的前提下管理自家太阳能电站
- 配合智能充电策略安排电池充放电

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
    x-axis ["2026-12-03", "2026-12-04", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 317 --> 325
    line [318, 319, 321, 322, 323, 322, 323, 324, 324]
```

2026-12-03 318 → 2027-01-01 324（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e30c3fd6ea59` · [字段定义](../../DATASET.md)*
