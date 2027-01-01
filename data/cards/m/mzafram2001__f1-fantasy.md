# mzafram2001/f1-fantasy

⭐ 24 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mzafram2001/f1-fantasy) · 个人维护

**面向分析者的 F1 Fantasy 历史数据自动更新数据集**

仓库在每个大奖赛周末后自动抓取、清洗并结构化官方 F1 Fantasy 数据，以 JSON 格式提供每轮的分项积分（排位/冲刺/正赛）、价格波动、车手选中率与车队统计，覆盖 2023 至 2026 赛季的累计数据。数据 schema 分 Meta、Drivers、Teams 三部分；README 给出 pandas 直接从 GitHub 读取的示例，并通过 GitHub Actions 自动更新。声明仅供教育与研究用途，数据来自公开来源。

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

- 每轮数据采用统一的 JSON schema（Meta/Drivers/Teams）
- 提供分项积分、价格、选中率与车队统计
- 依托 GitHub Actions 在每站比赛后自动更新
- README 含 pandas 直接读取 GitHub 数据的示例

## 适用场景

- 分析 F1 Fantasy 车手价格与积分的历史趋势
- 获取结构化数据用于机器学习实验
- 可视化各赛季车手与车队的积分表现

## 场景标签

 · 领域:体育/开放数据

## 证据(README 行号)

> L10: An open-source, automated historical dataset of F1 Fantasy statistics.
> L12: This repository automatically fetches, cleans, and structures official F1 Fantasy data after every Grand Prix weeke
> L25: Each round file (`data/{season}/round_{id}.json`) follows a standardized JSON schema divided into **Meta**, **Drive

## 星数曲线

```mermaid
xychart-beta
    title "mzafram2001/f1-fantasy 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-12-02 21 → 2027-01-01 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `552c4f110b1a` · [字段定义](../../DATASET.md)*
