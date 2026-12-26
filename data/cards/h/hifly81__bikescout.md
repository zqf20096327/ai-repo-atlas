# hifly81/bikescout

⭐ 24 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/hifly81/bikescout) · [官网](https://hifly81.github.io/bikescout/) · 个人维护

**面向骑行者的 AI 路线规划工具，生成骑行前简报**

BikeScout 将地图、天气与海拔数据转换为骑行前简报：生成环线与 A-to-B 路线，报告路面构成、坡度与爬坡分级；结合预报、降雨与土壤排水估算泥泞风险并给出 Go/No-Go 判定与最佳骑行窗口；推荐胎压、估算 e-MTB 电量消耗、生成补给计划与沿途 POI，并导出 GPX、海拔图与比赛 PDF。可通过 Streamlit 图形界面或任意 MCP 客户端使用，需 OpenRouteService API key；AI 引擎默认本地 GGUF 模型，也可接云端 OpenAI 兼容服务。采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成含路面构成、爬坡分级与技术难度的路线分析
- 结合天气预报、近期降雨与土壤排水的泥泞风险与 Go/No-Go 判定
- 推荐胎压、估算 e-MTB 电量消耗、生成补给计划与 POI
- 通过 MCP 资源导出 GPX、海拔图、战术地图与比赛 PDF

## 适用场景

- 为 MTB/gravel/公路/电助力车规划骑行路线并获取路面分析
- 出发前根据天气与地形判断是否出行及最佳时间窗口
- 根据车型与胎宽计算胎压并生成比赛战术 PDF
- 骑行后分析速度数据与当时地形条件的关联

## 场景标签

 · 领域:运动/户外工具

## 证据(README 行号)

> L11: **BikeScout turns map, weather and elevation data into a pre-ride briefing:** where to ride, what the surface will 
> L70: Ask in natural language; BikeScout resolves coordinates, routes, analyzes and returns a structured briefing.
> L64: The **AI engine** selector at the top of the sidebar lets you run a local GGUF model on your machine (default) or c

## 星数曲线

```mermaid
xychart-beta
    title "hifly81/bikescout 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-27 23 → 2026-12-26 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0debc7cf11c1` · [字段定义](../../DATASET.md)*
