# mominullptr/FIFA-World-Cup-2026-Dataset

⭐ 75 · Python · CC0-1.0 · 推送 2026-11-27 · [GitHub](https://github.com/mominullptr/FIFA-World-Cup-2026-Dataset) · [官网](https://mominullptr.github.io/FIFA-World-Cup-2026-Dataset/) · 个人维护

**覆盖 2026 世界杯全部 104 场比赛的 3NF 关系型数据集**

提供 FIFA 世界杯 2026（首届 48 队赛制）全程数据的规范化数据集：104 场比赛结果、48 队 1,248 名球员名单、逐分钟比赛事件、每队每场统计与 xG 指标，数据来源为 FIFA.com 及验证供应商。以 SQLite、Apache Parquet 与 CSV 三种格式分发，含 3NF 关系模型与外键，另附 65 个无泄漏预赛特征的机器学习矩阵及基线基准结果。配套 13 阶段程序化验证脚本，随附 Research Square 数据描述论文供引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种格式分发：SQLite 数据库、Snappy 压缩 Parquet、RFC 4180 CSV
- 65 特征无泄漏比赛预测矩阵（ELO、FIFA 排名、阵容市值、滚动状态等）
- 13 阶段程序化验证脚本与 30 场官方 TSG 抽检
- 内置 XGBoost/随机森林/逻辑回归基线基准表

## 适用场景

- 训练足球比赛结果预测的分类模型
- 用 SQL 对赛事、球员、事件做关系型分析
- 作为体育分析课程或论文的数据基础

## 场景标签

 · 领域:体育数据/数据科学

## 证据(README 行号)

> L48: **The most complete and actively maintained FIFA World Cup 2026 relational benchmark.** A clean, authentic, 3NF-nor
> L87: - **ML-Ready Feature Set**: A curated dataset with 65 pre-calculated features (ELO ratings, FIFA rankings, squad ma
> L112: Skip tedious feature engineering. This repository provides pre-engineered machine learning matrices in `data/ml/`:

## 星数曲线

```mermaid
xychart-beta
    title "mominullptr/FIFA-World-Cup-2026-Dataset 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-26", "2026-11-29"]
    y-axis "stars" 67 --> 76
    line [68, 69, 72, 73, 74, 75, 75]
```

2026-10-27 68 → 2026-11-29 75（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `25c931e471b9` · [字段定义](../../DATASET.md)*
