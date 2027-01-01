# Zara-Toorox/weather-fusion-ai

⭐ 47 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Zara-Toorox/weather-fusion-ai) · 个人维护

**Home Assistant 本地多源天气融合集成，学习本地微气候生成 7 天逐时预报**

以 Home Assistant 自定义集成形式运行，将 4 个独立天气源（Open-Meteo、Bright Sky、wttr.in、Pirate Weather）作为专家，按 6 种云类型分别维护权重做融合，再经 5 层修正管道与 11 种本地模式检测，用用户自有传感器逐时观测持续校正，输出逐时与逐日预报实体。全部计算与学习在本地 HA 实例内完成，不依赖任何外部 AI 服务。通过 HACS 或手动复制安装，需 HA 2026.3.0+；部分代码经 PyArmor 混淆。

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

- 4 源专家融合，按云类型维护独立权重（EMA 优化）
- 5 层修正管道：逐时偏差、云类型、组合、季节、模式
- 从本地传感器学习，识别 11 种位置特定天气模式
- 无 LLM、无遥测，学习数据仅存本地

## 适用场景

- 结合自有温湿度/气压/雨量传感器生成贴合 microclimate 的预报
- 在 Home Assistant 中替代单一气象源预报实体
- 离线隐私场景下保持本地预报校正能力

## 场景标签

 · 领域:智能家居/天气数据

## 证据(README 行号)

> L10: Your location. Your data. Your AI. Weather Fusion AI combines multiple independent weather sources into an intellig
> L210: **No Large Language Models involved** — There is no connection to ChatGPT, Claude, Gemini, Grok, or any other AI s

## 星数曲线

```mermaid
xychart-beta
    title "Zara-Toorox/weather-fusion-ai 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 45, 46, 47, 47]
```

2026-12-03 44 → 2027-01-01 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8bf16d4e5ca9` · [字段定义](../../DATASET.md)*
