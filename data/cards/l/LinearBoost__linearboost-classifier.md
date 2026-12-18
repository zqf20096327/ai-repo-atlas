# LinearBoost/linearboost-classifier

⭐ 232 · Jupyter Notebook · MIT · 推送 2026-12-16 · [GitHub](https://github.com/LinearBoost/linearboost-classifier) · 个人维护

**给需要快速分类建模的用户提供基于 SEFR 的 boosting 分类器**

以 scikit-learn 估计器形式提供的 Python 包：LinearBoostClassifier 在线性分类器 SEFR 上做 boosting，支持梯度提升（log-loss）与 AdaBoost 式样本重加权（SAMME/SAMME.R）两种模式，可选线性、多项式、RBF、sigmoid 核，并通过 RFF/Nyström 核近似将训练降到线性时间。另含 SEFRBoostClassifier/Regressor（树节点用 SEFR 超平面分裂的 oblique GBDT）。支持 class_weight、自定义损失、subsampling/shrinkage、早停（含 OOB 评估）。需注意 SEFR 要求非负特征，SEFRBoost 官方建议配 MinMaxScaler。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 SEFR 线性分类器的 gradient/AdaBoost 双模式 boosting
- RFF 与 Nyström 核近似支持线性时间训练
- 完全遵循 scikit-learn API，可进 pipeline 与网格搜索
- SEFRBoost 提供树节点 SEFR 超平面分裂的分类与回归

## 适用场景

- 在表格数据上快速训练分类模型
- 处理类别不平衡的二分类任务
- 需要自定义损失函数的优化目标建模

## 场景标签

 · 领域:机器学习/分类算法

## 证据(README 行号)

> L27: LinearBoost is a boosting classifier built on the linear classifier SEFR: it trains SEFR classifiers in sequence, b
> L227: - Both SEFR and LinearBoostClassifier classes are refactored to fully adhere to Scikit-learn's conventions and API

## 星数曲线

```mermaid
xychart-beta
    title "LinearBoost/linearboost-classifier 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-10", "2026-12-18"]
    y-axis "stars" 229 --> 233
    line [230, 231, 232, 232]
```

2026-11-19 230 → 2026-12-18 232（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `18e8d71701a3` · [字段定义](../../DATASET.md)*
