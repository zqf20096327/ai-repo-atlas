# Zara-Toorox/Solar-Forecast-ML

⭐ 322 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Zara-Toorox/Solar-Forecast-ML) · [官网](https://solarforecastml.com/en/) · 个人维护

**Home Assistant 本地 AI 光伏发电预测集成，数据不出户**

SFML 是一个 Home Assistant 集成，在用户自有硬件上运行带注意力机制的 Transformer，基于历史发电量、天气数据与系统几何信息训练模型，输出未来 72 小时的逐小时光伏发电预测，并以 Home Assistant 传感器形式发布。需 DC 功率传感器（含电池时需 PV-to-battery 传感器）与系统参数（kWp、朝向、倾角）。通过 HACS 或手动复制安装，代码部分经 PyArmor 保护，许可为专有非商用，个人与教育用途免费。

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

- 本地 Attention Transformer，在家庭服务器资源限制内运行，不依赖 TensorFlow/PyTorch
- 基于多年天气与气候数据预训练，再学习用户自身系统数据
- 学习遮挡、逆变器限功率等本地因素并给出可量化的预测准确度
- 附带可选 STATS/Kepler 模块：仪表盘卡片、智能充电、房间加热建议

## 适用场景

- 在 Home Assistant 中获得本地逐小时光伏发电预测
- 基于电价与预测做电池智能充电安排
- 评估自家光伏系统的实际发电表现与遮挡影响

## 场景标签

 · 领域:智能家居/能源管理

## 证据(README 行号)

> L5:  The first and only Home Assistant integration that forecasts solar production with a local AI — a transformer with 
> L35: Solar Forecast ML runs a complete local AI stack inside Home Assistant. It trains on your measurements, corrects it
> L50: Solar Forecast ML builds a **digital twin of your system** instead: solar physics, weather data, your system geomet

## 星数曲线

```mermaid
xychart-beta
    title "Zara-Toorox/Solar-Forecast-ML 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-12-04", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 317 --> 323
    line [318, 319, 318, 319, 321, 322, 322]
```

2026-11-19 318 → 2026-12-18 322（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a929d2c761ad` · [字段定义](../../DATASET.md)*
