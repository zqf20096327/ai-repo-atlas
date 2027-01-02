# MHKhan50/kaggle-playground-series

⭐ 9 · Jupyter Notebook · MIT · 推送 2027-01-01 · [GitHub](https://github.com/MHKhan50/kaggle-playground-series) · 个人维护

**Kaggle Playground 系列每日增量实验代码与日志**

作者参加 Kaggle Tabular Playground Series 的日常实验仓库：Notebook 每天在前一天基础上做一项真实改动，用 5 折交叉验证评分并生成 submission.csv 与实验日志。任务类型（二分类/回归）、目标列与 ID 列从 sample_submission.csv 读取，同一套代码可复用于每月赛题。文档列出了 7 天的实验序列（LightGBM/XGBoost/CatBoost 融合、频率特征、混合权重、学习率调整、多种子）。MIT 许可，单人维护。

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

- 每日一项真实改动的增量实验方法，5 折交叉验证评分
- 从 sample_submission.csv 自动读取任务配置，代码跨月度赛题复用
- 实验日志记录每项改动是否有效

## 适用场景

- 参考 Kaggle 表格赛的基线搭建与逐步改进路线
- 学习融合（blending）与调参实验的记录方法

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Code for my entries in the Kaggle Tabular Playground Series. Each day the notebook runs one experiment that makes a
> L17: The task (binary or regression), target and ID columns are read from `sample_submission.csv`, so the same code runs

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/kaggle-playground-series 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `06602678c9a8` · [字段定义](../../DATASET.md)*
