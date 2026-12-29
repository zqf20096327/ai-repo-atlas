# RohanPankaj/NBA-Prediction

⭐ 13 · Jupyter Notebook · BSD-2-Clause · 推送 2026-12-27 · [GitHub](https://github.com/RohanPankaj/NBA-Prediction) · 个人维护

**用机器学习预测 NBA 比赛比分与球员表现的项目**

从赛前信息出发预测 NBA 比赛比分与胜负概率的项目：抓取 cdn.nba.com 的每场技术统计、赛程与赔率，读取官方伤病报告作为缺席信息，按日期顺序重放比赛构建只含赛前信息的特征，训练多类模型（含图网络）的最终融合并输出当日比赛预测。首次运行需下载 2019-20 赛季以来全部数据，后续仅增量抓取并缓存于 raw/。提供实验脚本做因子研究与滚动前推对比，测试确保特征不泄露比赛结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 cdn.nba.com 抓取技术统计、赛程与赔率数据
- 结合 NBA 官方伤病报告推断球员缺席
- 按日期重放比赛构建无泄漏的赛前特征
- 球员级模型包含图网络结构

## 适用场景

- 预测当日 NBA 比赛比分与胜负概率
- 复现因子研究与模型对比实验
- 个人学习体育比赛预测的建模流程

## 场景标签

 · 领域:体育数据/预测分析

## 证据(README 行号)

> L3: Predicts the score and win probability of NBA games from pregame information.
> L36: |`nba_predictor/models.py`|All model types behind one interface|
> L38: |`nba_predictor/player_models.py`|Models that see only the expected players, including a graph network|

## 星数曲线

```mermaid
xychart-beta
    title "RohanPankaj/NBA-Prediction 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-28 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5ee7916a06f1` · [字段定义](../../DATASET.md)*
