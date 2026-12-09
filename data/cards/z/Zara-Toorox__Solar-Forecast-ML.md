# Zara-Toorox/Solar-Forecast-ML

⭐ 319 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Zara-Toorox/Solar-Forecast-ML) · [官网](https://solarforecastml.com/en/) · 个人维护

**Home Assistant 本地 AI 光伏发电预测集成**

在 Home Assistant 内运行的太阳能发电预测集成：基于带注意力机制的 Transformer，在用户自己的硬件上训练与推理，每小时为未来 72 小时生成分时预测。模型在多年天气气候数据上预训练，再学习用户屋顶的实测数据（遮荫、逆限功率、雪雾等），并把预测发布为 HA 传感器。需要直流功率传感器，不支持无直流读数或交流耦合电池系统。配套可选 STATS/Kepler 模块提供界面、智能充电与房间加热。部分代码用 PyArmor 保护，许可为专有非商业许可。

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

- 带注意力机制的 Transformer 在本地硬件上训练与预测，无云端 AI 参与
- 72 小时逐时预测，学习用户系统的遮荫、天气、板组与逆变器限制
- 通过 HACS 安装，支持 x86_64、ARM 与 Raspberry Pi
- 配套 STATS 界面模块与六张内置仪表盘卡片（部分功能需 x86_64 或为付费项）

## 适用场景

- 在 Home Assistant 中获得基于自家光伏系统实测数据训练的发电预测
- 根据预测结果做电池智能充电与用能规划
- 评估自家光伏系统实际的发电准确度与长期趋势

## 场景标签

 · 领域:智能家居/能源管理

## 证据(README 行号)

> L5:  The first and only Home Assistant integration that forecasts solar production with a local AI — a transformer with 
> L35: Solar Forecast ML runs a complete local AI stack inside Home Assistant. It trains on your measurements, corrects it
> L54: **SFML and STATS — who does what:** SFML is the integration. It learns, forecasts and publishes the forecast as Hom

## 星数曲线

```mermaid
xychart-beta
    title "Zara-Toorox/Solar-Forecast-ML 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-20", "2026-11-21", "2026-12-04", "2026-12-09"]
    y-axis "stars" 316 --> 320
    line [317, 318, 319, 318, 319, 319]
```

2026-11-10 317 → 2026-12-09 319（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8ac9a20c8b51` · [字段定义](../../DATASET.md)*
