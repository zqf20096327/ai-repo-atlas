# mzafram2001/f1-fantasy

⭐ 23 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mzafram2001/f1-fantasy) · 个人维护

**F1 Fantasy 历史统计数据集：每站赛后自动更新**

开源自动化数据集，每场 F1 大奖赛周末后自动抓取、清洗并结构化官方 Fantasy 数据，按标准化 JSON 模式（Meta/Drivers/Teams）存储每轮文件，含积分明细、价格波动、选取率与车队统计。README 提供 2023–2026 各赛季最终积分榜样例、完整字段说明及 pandas 直接读取的快速上手代码。数据来自公开来源，声明仅供教育与研究用途，更新依赖 GitHub Actions 与第三方库。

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

- 每站赛后通过 GitHub Actions 自动抓取并清洗官方 F1 Fantasy 数据
- 标准化 JSON 模式：积分明细、选取率、价格与车队统计
- 覆盖 2023–2026 多个赛季的历史数据，JSON 格式开放下载
- 快速上手：pandas 直接从 GitHub 读取轮次文件

## 适用场景

- 想做 F1 Fantasy 分数预测或选手机制分析的机器学习实验
- 对车手价格波动和玩家选取趋势做数据可视化
- 搭建 F1 数据分析或仪表盘时需要结构化历史数据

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `093051fdefa3` · [字段定义](../../DATASET.md)*
