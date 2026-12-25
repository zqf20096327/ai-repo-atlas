# elRadix/daikin_cycle_ml

⭐ 31 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/elRadix/daikin_cycle_ml) · 个人维护

**Home Assistant 集成：本地 ML 检测与自学习 Daikin 热泵启停行为**

面向 Daikin Altherma 热泵用户的 Home Assistant 自定义集成，从 ESPAltherma（ESP32 读取 X10A 端口）或 P1/P2 MQTT 桥接读取数据，全程本地运行、无云端依赖。提供逐模式循环检测与质量评分、COP/SPF/SCOP 计算、与内置 59 份数据表的对比、按室外温度带学习的行为基线与自适应阈值、周聚类异常检测、21 项告警、运行时长与能耗统计、周/月/年报告及建筑热损失测算。通过 HACS Marketplace 或手动复制安装，附带 5 张原生卡片、多语言界面与自动化 blueprint；仅读取数据，不写入设定值。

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

- 本地 ML：逐模式行为基线、自适应阈值与周聚类异常检测，全部在 Home Assistant 内运行
- 内置 59 份 Daikin 数据表，实测 COP 与同室外/水温条件的数据表值对比
- 循环质量 0-100 评分与 21 项告警（摆动、短运行、辅热、除霜、COP 下降等）
- 5 张原生卡片与 6 种语言界面，周/月/年/季报告支持同期对比

## 适用场景

- 监测 Daikin Altherma 热泵的启停循环质量与能效
- 通过本地学习获得水温（heating curve）调整建议
- 在 Energy dashboard 中跟踪压缩机与辅热的运行时长和电耗/热耗
- 量化房屋热损失与保温等级，与安装商的计算对比

## 场景标签

 · 领域:智能家居/能源监测

## 证据(README 行号)

> L5: Home Assistant integration that turns your ESPAltherma sensor or P1/P2 MQTT bridge into a **complete heat pump intel
> L93: - **Learns your installation.** A behaviour baseline per mode and outdoor
> L94:  band, adaptive thresholds and weekly clustering, all local.

## 星数曲线

```mermaid
xychart-beta
    title "elRadix/daikin_cycle_ml 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-25"]
    y-axis "stars" 18 --> 32
    line [19, 20, 21, 22, 23, 24, 25, 26, 27, 29, 30, 31, 31]
```

2026-11-26 19 → 2026-12-25 31（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `117aa83e9c58` · [字段定义](../../DATASET.md)*
