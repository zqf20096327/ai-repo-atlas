# NBA-Betting/NBA_AI

⭐ 133 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/NBA-Betting/NBA_AI) · [官网](https://nba-ai.us) · 个人维护

**用深度学习与传统 ML 预测 NBA 比赛让分与胜者的系统**

自动化每日流水线从 NBA API、ESPN 和 Covers 采集比赛数据、球员报告与盘口，写入 SQLite；多个预测引擎（分层神经架构 Phase5、时序 Transformer Phase3、Ridge/XGBoost/MLP 及等权 Ensemble）生成赛前让分与胜者预测；Flask Web 应用将预测与 Vegas 盘口并列展示，仪表盘跟踪各模型赛后表现。仓库附带四个已训练模型的起步数据库，深度学习模型需自行用约 28GB 的全量数据库训练，其中 Phase3 训练需要 CUDA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动流水线采集数据并生成赛前预测
- 5 类预测引擎含等权 Ensemble（spread 算术平均、胜率 log-odds 平均）
- Flask Web 应用展示预测与 Vegas 盘口对比及模型表现仪表盘
- 起步数据库含四个开箱即用的已训练模型

## 适用场景

- 本地运行 NBA 赛前预测流水线并跟踪模型战绩
- 用比赛逐回合数据训练分层或 Transformer 预测模型
- 对比自家模型与 Vegas 收盘线的差距

## 场景标签

 · 领域:体育数据/预测分析

## 证据(README 行号)

> L9: #### Using AI to predict the outcomes of NBA games.
> L13: The system runs a fully automated daily pipeline that collects game data, updates player ability models, and genera

## 星数曲线

```mermaid
xychart-beta
    title "NBA-Betting/NBA_AI 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 127 --> 134
    line [128, 129, 130, 131, 132, 133, 132, 133, 133]
```

2026-11-20 128 → 2026-12-19 133（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `45e0ec2a4651` · [字段定义](../../DATASET.md)*
