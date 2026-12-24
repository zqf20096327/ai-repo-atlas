# elRadix/daikin_cycle_ml

⭐ 31 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/elRadix/daikin_cycle_ml) · 个人维护

**Home Assistant 本地 ML 热泵循环监测集成**

面向 Daikin Altherma 热泵用户的 Home Assistant 自定义集成：通过 ESPAltherma（ESP32 读 X10A 端口）或 P1/P2 MQTT 桥接读取总线数据，提供循环检测与质量评分、分模式 COP/SPF 计算、与 59 份内置数据表对比、供暖曲线建议、21 种本地告警，以及自适应阈值与周聚类等本地机器学习功能。数据全部本地处理，无云端与账号。通过 HACS Marketplace 或手动复制目录安装，支持六种语言卡片。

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

- 本地运行循环检测，按模式对每次压缩机运行 0-100 评分
- 59 份内置 Daikin 数据表，实测 COP 与同温工况对比
- 本地机器学习：行为基线、自适应阈值、周聚类与异常告警
- 五张原生仪表卡片与五类自动化 blueprint

## 适用场景

- 监测我家 Daikin Altherma 热泵的循环质量与 COP 效率
- 在 Home Assistant 能源面板记录热泵电耗与产热
- 通过告警发现频繁启停、辅助加热器使用异常等问题
- 根据学到的供暖曲线建议调整出水温度

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Home Assistant integration that turns your ESPAltherma sensor or P1/P2 MQTT bridge into a **complete heat pump intel
> L11: **Local-only. No cloud. No accounts.** Everything runs inside your Home Assistant box.
> L93: - **Learns your installation.** A behaviour baseline per mode and outdoor

## 星数曲线

```mermaid
xychart-beta
    title "elRadix/daikin_cycle_ml 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 17 --> 32
    line [18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 29, 30, 31, 31]
```

2026-11-25 18 → 2026-12-24 31（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `34ea02d5abc7` · [字段定义](../../DATASET.md)*
