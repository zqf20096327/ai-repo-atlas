# elRadix/daikin_cycle_ml

⭐ 30 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/elRadix/daikin_cycle_ml) · 个人维护

**为 Home Assistant 用户提供 Daikin 热泵本地 ML 分析集成**

Home Assistant 自定义集成，通过 ESPAltherma（ESP32 读 X10A 端口）或 P1/P2 MQTT 桥读取 Daikin Altherma 热泵数据，全部在本地运行、无云端依赖。功能包括：每次压缩机启停的循环检测与 0-100 质量评分、按模式的 COP 与季节性 SPF、对照 59 份内置 Daikin 数据表的性能比对、基于自身 COP 学习的供暖曲线建议、21 项本地 ML 告警、周/月/年报告、建筑热损失与保温等级测算。提供 5 张原生 HA 卡片（英/荷/法/意语）及行为自动化蓝图。仅读取不写入设定值。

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

- 循环检测、按模式 COP 与季节性 SPF、天气归一化退化分析
- 21 项本地 ML 告警：摆动模式、短循环、COP 下降、异常检测等
- 内置 59 份 Daikin 数据表用于性能比对，支持自建模型数据
- 5 张原生 HA 卡片与自动寻址实体的自动化蓝图

## 适用场景

- 在家用 Home Assistant 中监测 Daikin Altherma 热泵的运行效率
- 接收短循环、备用加热器使用等异常的本地告警
- 根据学习到的供暖曲线建议调节出水温度
- 生成周/月/年能耗与 COP 报告并与往年同期对比

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Home Assistant integration that turns your ESPAltherma sensor or P1/P2 MQTT bridge into a **complete heat pump intel
> L11: **Local-only. No cloud. No accounts.** Everything runs inside your Home Assistant box.
> L93: - **Learns your installation.** A behaviour baseline per mode and outdoor

## 星数曲线

```mermaid
xychart-beta
    title "elRadix/daikin_cycle_ml 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 15 --> 31
    line [16, 17, 19, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 29, 30]
```

2026-11-20 16 → 2026-12-19 30（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `61330ce9bfec` · [字段定义](../../DATASET.md)*
