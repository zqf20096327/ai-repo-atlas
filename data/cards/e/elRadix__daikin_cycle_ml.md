# elRadix/daikin_cycle_ml

⭐ 31 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/elRadix/daikin_cycle_ml) · 个人维护

**为 Daikin 热泵用户提供的 Home Assistant 本地 ML 监测集成**

Home Assistant 自定义集成，读取 ESPAltherma（ESP32 接 X10A 端口）或 P1/P2 MQTT 桥采集的 Daikin Altherma 热泵数据，本地完成循环检测与评分、分模式 COP、季节 SPF、性能退化追踪、运行/能耗统计、基于自身 COP 学习的加热曲线建议及 19+ 项告警。内置 59 份数据手册对照与 5 张原生卡片，通过 HACS Marketplace 安装，仅读取不写入，无云依赖。许可证限个人/教育/非商业用途。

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

- 循环检测并按运行长度、ΔT、暂停、辅助加热与除霜打 0-100 分
- 分模式 COP 与季节 SPF，59 份 Daikin 数据手册对照比较
- 从自身 COP 学习加热曲线建议与自适应阈值、周聚类，全部本地运行
- 5 张集成内置原生卡片与 5 个自动化 blueprint

## 适用场景

- 在 Home Assistant 中监测 Daikin Altherma 热泵的 COP 与运行循环
- 检测摆动式启停、短循环等运行异常并接收告警
- 根据学习到的建议调整出水温度与加热曲线
- 按周/月/年生成能效报告并做同气象对比

## 场景标签

 · 领域:智能家居/能源监测

## 证据(README 行号)

> L5: Home Assistant integration that turns your ESPAltherma sensor or P1/P2 MQTT bridge into a **complete heat pump intel
> L111: It only reads: no setpoint writes, no cloud, no telemetry.
> L94:  band, adaptive thresholds and weekly clustering, all local.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bf1ba8316551` · [字段定义](../../DATASET.md)*
