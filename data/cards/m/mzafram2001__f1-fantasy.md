# mzafram2001/f1-fantasy

⭐ 23 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mzafram2001/f1-fantasy) · 个人维护

**F1 Fantasy 历史数据的自动化开源数据集**

每次大奖赛周末后自动抓取、清洗并结构化官方 F1 Fantasy 数据，以标准化 JSON 格式按赛季/分站存储，包含车手与车队的积分明细（排位/冲刺/正赛）、价格波动、选择率等字段，通过 GitHub Actions 自动更新。面向数据分析、机器学习与数据可视化用途，README 给出用 pandas 直接读取的示例，并声明数据来自公开来源、仅用于教育与研究目的。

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

- 每个分站生成标准化 JSON 文件（Meta/Drivers/Teams 三部分结构）
- 含积分明细、资产价格、选择率等结构化字段
- 依赖 GitHub Actions 在每站赛后自动更新
- 提供 pandas 直接读取 GitHub 数据的快速上手示例

## 适用场景

- 分析 F1 车手与车队的历史 Fantasy 积分与价格走势
- 为 Fantasy 策略训练机器学习模型
- 做 F1 数据可视化项目

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: An open-source, automated historical dataset of F1 Fantasy statistics.
> L12: This repository automatically fetches, cleans, and structures official F1 Fantasy data after every Grand Prix weeke
> L25: Each round file (`data/{season}/round_{id}.json`) follows a standardized JSON schema divided into **Meta**, **Drive

## 星数曲线

```mermaid
xychart-beta
    title "mzafram2001/f1-fantasy 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-16", "2026-12-20"]
    y-axis "stars" 15 --> 24
    line [16, 17, 18, 19, 21, 22, 23, 23]
```

2026-11-21 16 → 2026-12-20 23（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6c82cd147407` · [字段定义](../../DATASET.md)*
