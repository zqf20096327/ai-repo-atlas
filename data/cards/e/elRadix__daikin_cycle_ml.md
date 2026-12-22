# elRadix/daikin_cycle_ml

⭐ 31 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/elRadix/daikin_cycle_ml) · 个人维护

**为 Home Assistant 用户提供 Daikin 热泵运行的本地 ML 分析与告警**

Home Assistant 自定义集成，读取 ESPAltherma（ESP32 接 X10A 端口）或 P1/P2 MQTT 桥的数据，对 Daikin Altherma 热泵做循环检测与质量评分、按模式的 COP/SPF 计算、基于 59 份内置数据表的对比、热曲线建议、21 项告警（含 ML 异常检测、周聚类基线）以及运行时长/能耗统计。完全本地运行、无云端。通过 HACS/Marketplace 安装，提供五张原生卡片与多个自动化蓝图，支持英/荷/法/意/德五种语言。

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

- 本地 ML：逐模式行为基线、自适应阈值与周聚类，全部本地运行
- 59 份内置 Daikin 数据表，按相同室外/水温对比实测 COP
- 循环检测与 0-100 质量评分，21 项告警支持静音时段与自定义通知实体
- 五张集成自带的原生卡片与自动化蓝图（LWT 调节、启停、P1/P2 曲线同步等）

## 适用场景

- 监控我家 Daikin Altherma 热泵的 COP 和循环质量
- 在热泵出现摆动、短循环或辅助电加热时收到本地告警
- 让集成学习我的安装并给出水温（热曲线）调整建议
- 按周/月/年对比热泵能耗与效率，做度日归一化分析

## 场景标签

 · 领域:智能家居/能源监控

## 证据(README 行号)

> L5: Home Assistant integration that turns your ESPAltherma sensor or P1/P2 MQTT bridge into a **complete heat pump intel
> L89: - **21 alerts.** Pendulum, short runs, backup heater and defrost use,
> L93: - **Learns your installation.** A behaviour baseline per mode and outdoor

## 星数曲线

```mermaid
xychart-beta
    title "elRadix/daikin_cycle_ml 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 17 --> 32
    line [19, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 29, 30, 31, 31]
```

2026-11-23 19 → 2026-12-22 31（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cf90762258ff` · [字段定义](../../DATASET.md)*
