# BrendanH18/OpenStreetDrive

⭐ 17 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/BrendanH18/OpenStreetDrive) · [官网](https://brendanh18.github.io/OpenStreetDrive/) · 个人维护

**基于 OpenStreetMap 的 3D 驾驶模拟器与基准，供对比不同 AI 驾驶决策**

运行在浏览器中的开源 3D 驾驶模拟器，地图数据来自 OpenStreetMap，覆盖加拿大 11 座城市的 12 个街区，内置交通、行人、天气与省级交通规则。支持四种驾驶员：规则基线、决策模型（如 TypeSafe AI 的 Jev）、聊天 LLM 与自定义 JavaScript agent，所有 AI 驾驶员共享相同的观测、候选机动、控制器与紧急制动，以隔离决策差异。包含 60 个固定种子挑战、路考路线、城市套件与自由驾驶，提供排行榜与回放。声明仅为研究模拟器，不可用于真实车辆。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种驾驶员类型在同一街道与安全过滤下对比决策
- 浏览器运行无需前端构建， twelve 地图包捆绑内置
- AI eyes 叠加层展示可见/遮挡危险与候选机动被拒原因
- 支持自定义 JavaScript agent 与 /arena、/bench 评估

## 适用场景

- 在固定种子挑战上对比规则、决策模型与 LLM 驾驶员
- 编写自定义 JavaScript agent 参与基准评测
- 作为行人安全与省级交规的教学演示
- 本地自由驾驶并配置天气与时段

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L3: OpenStreetDrive is an open-source 3D driving simulator and benchmark built on OpenStreetMap. Compare the built-in ru
> L13: Any of four driver types can take the wheel: a deterministic `Rules` baseline, a decision model such as TypeSafe AI
> L68: In the driving HUD, click **Decision** (TypeSafe for Jev, OpenRouter Decisions, SubQ, Liquid AI, Baseten, DeepInfra

## 星数曲线

```mermaid
xychart-beta
    title "BrendanH18/OpenStreetDrive 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-26", "2026-12-27"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-04 15 → 2026-12-27 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b68374de1b66` · [字段定义](../../DATASET.md)*
