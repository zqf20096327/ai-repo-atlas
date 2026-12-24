# hexsyro/kaggle-dress-rehearsal

⭐ 44 · HTML · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hexsyro/kaggle-dress-rehearsal) · 个人维护

**Kaggle 验证纪律教学项目：分层CV、三种调参策略与公私榜模拟**

以 Telco 客户流失数据集为载体的模型选择实验项目，面向学习 Kaggle 竞赛验证方法的用户。核心机制包括：对比普通 KFold 与 StratifiedKFold 的折间稳定性、在同一搜索空间下对比 GridSearchCV / RandomizedSearchCV / Optuna 三种调参策略的得分与耗时，以及用模拟的 public/private 排行榜切分（各 1,409 行）探测榜单过拟合。代码以 src/ 模块与 5 个 Kaggle notebook 提供，全部指标为 ROC-AUC，固定种子 42。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KFold vs StratifiedKFold 折间稳定性量化对比（分层后正类占比标准差从 0.0072 降至 0.0002）
- GridSearchCV、RandomizedSearchCV、Optuna 三种搜索策略同空间对比并计时
- 模拟 public/private 排行榜切分检测 leaderboard overfitting
- 提供端到端 Kaggle notebook 与可复用 src/ 代码

## 适用场景

- 练习在类别不平衡数据上选择正确的交叉验证方式
- 学习比较网格搜索、随机搜索与贝叶斯优化的成本收益
- 理解对 public 榜反复调参可能带来的私有榜风险
- 复现或扩展排行榜过拟合实验（更小的 public 切分、更大的搜索空间）

## 场景标签

`教程课程` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This project runs a full, disciplined model-selection pipeline that mimics exactly what a real Kaggle competition de
> L85: ## 📊 Skills Practiced

## 星数曲线

```mermaid
xychart-beta
    title "hexsyro/kaggle-dress-rehearsal 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 43 --> 46
    line [45, 44, 44]
```

2026-11-25 45 → 2026-12-24 44（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `cb247b10ac44` · [字段定义](../../DATASET.md)*
