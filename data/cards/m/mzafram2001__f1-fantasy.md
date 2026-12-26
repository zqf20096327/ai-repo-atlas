# mzafram2001/f1-fantasy

⭐ 23 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mzafram2001/f1-fantasy) · 个人维护

**面向分析师与开发者的 F1 Fantasy 历史数据自动化数据集**

该仓库在每站大奖赛周末后自动抓取、清洗并结构化官方 F1 Fantasy 数据，按赛季与轮次以 JSON 文件形式发布，每轮文件遵循统一的 Meta/Drivers/Teams 模式，包含积分明细（排位/冲刺/正赛）、价格波动、选手选择率与车队统计。数据经 GitHub Actions 自动更新，README 给出直接从 GitHub 用 pandas 加载数据的示例。数据来自公开来源，仅供教育与科研用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每站比赛后自动抓取、清洗并结构化官方 F1 Fantasy 数据
- 标准化 JSON 模式：Meta/Drivers/Teams，含积分明细、价格与选择率
- 覆盖 2023–2026 多赛季的历史数据
- 通过 GitHub Actions 自动更新

## 适用场景

- 分析 F1 车手与车队的 Fantasy 积分走势
- 为机器学习模型构建 F1 Fantasy 历史训练数据
- 做数据可视化与赛前选人趋势研究

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: An open-source, automated historical dataset of F1 Fantasy statistics.
> L12: This repository automatically fetches, cleans, and structures official F1 Fantasy data after every Grand Prix weeke
> L25: Each round file (`data/{season}/round_{id}.json`) follows a standardized JSON schema divided into **Meta**, **Drive

## 星数曲线

```mermaid
xychart-beta
    title "mzafram2001/f1-fantasy 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-16", "2026-12-26"]
    y-axis "stars" 16 --> 24
    line [17, 18, 19, 21, 22, 23, 23]
```

2026-11-27 17 → 2026-12-26 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `20c9a3e59e1b` · [字段定义](../../DATASET.md)*
