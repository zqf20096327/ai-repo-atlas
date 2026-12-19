# LinearBoost/linearboost-classifier

⭐ 232 · Jupyter Notebook · MIT · 推送 2026-12-16 · [GitHub](https://github.com/LinearBoost/linearboost-classifier) · 个人维护

**基于 SEFR 线性分类器的快速 boosting 分类 Python 库**

提供 LinearBoostClassifier 与 SEFRBoost（含 SEFRBoostRegressor）两个 scikit-learn 风格的估计器：以快速线性分类器 SEFR 为基学习器，通过 log-loss 梯度提升或 AdaBoost 式（SAMME/SAMME.R）样本重加权序列训练，可选核特征（RBF/多项式）与 RFF/Nyström 核近似。支持 class_weight、自定义损失、子采样、shrinkage、早停（验证集或 OOB）。通过 PyPI 分发，提供 Jupyter 演示 notebook 与 Optuna 调参示例；v0.2.0 前版本存在已修复的安全问题。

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

- 梯度提升与 AdaBoost（SAMME/SAMME.R）两种提升方式可选
- RFF/Nyström 核近似将核方法映射到低维特征空间
- 支持 class_weight、F1 优化、子采样与早停（含 OOB）
- SEFRBoost 提供树节点 SEFR 斜超平面分裂，含特征筛选参数

## 适用场景

- 在中小规模表格数据上做二分类/回归建模
- 在 scikit-learn Pipeline 中替换现有分类器进行交叉验证实验
- 类别不平衡数据需要 F1 优先的模型训练
- 非线性核分类但希望避免 O(n²) 核矩阵内存开销

## 场景标签

 · 领域:机器学习/分类算法

## 证据(README 行号)

> L27: LinearBoost is a boosting classifier built on the linear classifier SEFR: it trains SEFR classifiers in sequence, b
> L117: from linearboost import SEFRBoostClassifier, SEFRBoostRegressor

## 星数曲线

```mermaid
xychart-beta
    title "LinearBoost/linearboost-classifier 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-10", "2026-12-19"]
    y-axis "stars" 229 --> 233
    line [230, 231, 232, 232]
```

2026-11-20 230 → 2026-12-19 232（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `71924e692d03` · [字段定义](../../DATASET.md)*
