# mehmetkahya0/f1-race-prediction

⭐ 50 · Python · 推送 2026-10-29 · [GitHub](https://github.com/mehmetkahya0/f1-race-prediction) · 个人维护

**F1 车迷的 2026 赛季逐圈比赛模拟与胜负概率预测工具**

面向 2026 赛季的逐圈 F1 比赛模拟器，结合蒙特卡洛比赛引擎、2024-2025 真实比赛结果与圈速数据、以及在 191 场真实比赛（2018-2026）上训练的 Random Forest 位置预测模型。模拟涵盖排位赛、轮胎磨损、油耗、进站、事故、天气与 2026 新规则（MGU-K、主动空气动力学、Audi/Cadillac 车队）。混合预测层将模拟引擎、真实数据偏移（权重 0.5）与 ML 偏移（权重 0.25）加权合成每圈圈速。README 声明仅供娱乐与教育用途，非博彩工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 蒙特卡洛逐圈模拟引擎：排位赛、轮胎/油耗/进站/事故/天气全建模
- Random Forest 模型基于 191 场真实比赛预测名次变化，输出获胜与登台概率
- 接入 Jolpica/Ergast 与 Open-Meteo 免登录数据源，缓存约 125 次请求
- 7 类可视化图表保存为 PNG，菜单驱动交互

## 适用场景

- 模拟 2026 赛季任一分站的全周末比赛结果
- 查看每位车手的获胜/登台概率与预测名次
- 分析车手/车队基于真实数据的赛道表现

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A lap-by-lap Formula 1 race simulator for the 2026 season that blends a Monte Carlo race engine, real F1 results a
> L86: |🤖|**Machine learning**|Random Forest trained on 191 real races (2018–2026) shifts each driver's pace; win and podi

## 星数曲线

```mermaid
xychart-beta
    title "mehmetkahya0/f1-race-prediction 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-11-06 50 → 2026-12-06 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `cb122151199d` · [字段定义](../../DATASET.md)*
