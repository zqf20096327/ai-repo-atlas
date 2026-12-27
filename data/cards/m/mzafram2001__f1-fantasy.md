# mzafram2001/f1-fantasy

⭐ 23 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mzafram2001/f1-fantasy) · 个人维护

**面向分析者的 F1 Fantasy 自动更新历史数据集**

该仓库在每站大奖赛周末后自动抓取、清洗并结构化官方 F1 Fantasy 数据，按 JSON 格式提供每轮车手与车队的积分明细、价值波动、选用率及车队统计，覆盖多个赛季。README 给出标准化数据 schema（Meta/Drivers/Teams），并用 pandas 从 GitHub 直接加载数据的快速开始示例。数据通过 skelmis-f1-fantasy、jolpica-f1 等公开工具获取，仅供教育与研究用途，README 未包含模型训练或推理流程。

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
- 标准化 JSON schema，含积分明细、价值、选用率等字段
- 提供 pandas 直接从 GitHub 加载数据的示例
- 覆盖 2023-2026 多赛季车手/车队积分榜

## 适用场景

- 做 F1 Fantasy 相关的数据分析与可视化
- 构建基于历史 Fantasy 数据的机器学习实验
- 查询车手价格与选用率的历史变化

## 场景标签

 · 领域:体育数据/Fantasy 数据集

## 证据(README 行号)

> L10: An open-source, automated historical dataset of F1 Fantasy statistics.
> L12: This repository automatically fetches, cleans, and structures official F1 Fantasy data after every Grand Prix weeke
> L25: Each round file (`data/{season}/round_{id}.json`) follows a standardized JSON schema divided into **Meta**, **Drive

## 星数曲线

```mermaid
xychart-beta
    title "mzafram2001/f1-fantasy 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-16", "2026-12-27"]
    y-axis "stars" 17 --> 24
    line [18, 19, 21, 22, 23, 23]
```

2026-11-28 18 → 2026-12-27 23（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f933f611d2db` · [字段定义](../../DATASET.md)*
