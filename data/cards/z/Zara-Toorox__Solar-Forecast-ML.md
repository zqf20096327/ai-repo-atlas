# Zara-Toorox/Solar-Forecast-ML

⭐ 324 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Zara-Toorox/Solar-Forecast-ML) · [官网](https://solarforecastml.com/en/) · 个人维护

**Home Assistant 本地 AI 光伏发电量预测集成**

运行在 Home Assistant 内的太阳能发电预测集成：基于注意力机制的 Transformer 模型在用户自有硬件上训练与推理，结合天气数据与系统几何参数生成未来 72 小时的逐小时发电预测，并输出准确率、偏差等质量指标。无云服务、无外部 AI 调用。要求 DC 功率传感器与系统参数配置；核心代码部分使用 PyArmor 保护，许可为专有非商业（个人与教育免费）。可选配套模块提供 UI 与能源管理功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行注意力 Transformer，训练与预测均在自有硬件上完成
- 72 小时逐小时预测，学习阴影、天气与逆变器限幅等因素
- 按自身安装实测数据持续训练并报告预测准确度
- HACS 安装，自带六种仪表盘卡片（配套模块）

## 适用场景

- 为自己屋顶的光伏系统生成考虑遮挡的本地发电预测
- 在不外传数据的家用服务器上运行太阳能预测
- 结合电价与预测做电池充电计划（配套模块）

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The first and only Home Assistant integration that forecasts solar production with a local AI — a transformer with 
> L35: Solar Forecast ML runs a complete local AI stack inside Home Assistant. It trains on your measurements, corrects it
> L42: - **A transformer with attention, inside Home Assistant.** Not a call to a remote model — the architecture itself r

## 星数曲线

```mermaid
xychart-beta
    title "Zara-Toorox/Solar-Forecast-ML 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 317 --> 325
    line [318, 319, 321, 322, 323, 322, 323, 324, 324]
```

2026-12-02 318 → 2026-12-31 324（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b05b8439ce4a` · [字段定义](../../DATASET.md)*
