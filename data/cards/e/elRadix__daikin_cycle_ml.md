# elRadix/daikin_cycle_ml

⭐ 32 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/elRadix/daikin_cycle_ml) · 个人维护

**Home Assistant 插件：本地 ML 分析大金热泵启停与能效**

读取 ESPAltherma（ESP32 接 X10A 端口）或 P1/P2 MQTT 桥的传感器数据，对大金 Altherma 热泵做压缩机启停循环检测与 0-100 质量评分、按模式计算 COP/SPF/SCOP、与内置 59 份官方数据表对比，并在本地学习各模式的运行基线、自适应阈值与周聚类以产生 ML 异常告警（共 21 类），全部在本机运行、不连云端。另提供 5 张原生仪表卡片、6 种语言与控制用 Blueprint。安装走 HA Marketplace/HACS 或手动拷贝。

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

- 循环检测与质量评分：按制冷/热水/制热模式输出 0-100 分
- 本地 ML：按模式与室外温度带学习行为基线、自适应阈值与周聚类
- 内置 59 份数据表，实测 COP 与同温工况数据表值对比
- 5 张集成自带的原生卡片与自动化 Blueprint

## 适用场景

- 监测大金 Altherma 热泵的启停摆动与短循环问题
- 在 Home Assistant 能源面板记录压缩机与辅助电热的电量
- 依据学习到的 COP 曲线调整出水温度设定
- 对比去年同期与天气修正后的能效衰减

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Home Assistant integration that turns your ESPAltherma sensor or P1/P2 MQTT bridge into a **complete heat pump intel
> L91: - **21 alerts.** Pendulum, short runs, backup heater and defrost use,
> L96:  band, adaptive thresholds and weekly clustering, all local.

## 星数曲线

```mermaid
xychart-beta
    title "elRadix/daikin_cycle_ml 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-28"]
    y-axis "stars" 20 --> 33
    line [21, 22, 23, 24, 25, 26, 27, 29, 30, 31, 32, 32]
```

2026-11-29 21 → 2026-12-28 32（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ece1857cf317` · [字段定义](../../DATASET.md)*
