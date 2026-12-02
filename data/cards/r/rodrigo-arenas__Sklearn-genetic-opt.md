# rodrigo-arenas/Sklearn-genetic-opt

⭐ 398 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/rodrigo-arenas/Sklearn-genetic-opt) · [官网](https://sklearngeneticopt.rodrigo-arenas.com) · 个人维护

**为 scikit-learn 用户提供遗传算法超参调优与特征选择库**

基于进化算法的 scikit-learn 模型调优库：GASearchCV 做超参数搜索，GAFeatureSelectionCV 做特征选择，均以交叉验证评估候选、拟合并暴露 predict 接口。内置 DEAP 优化器，另提供 scipy、nevergrad、cmaes、pymoo 四个可选后端（pip extras 安装），五个引擎均支持实时绘图、早停与从已完成代际恢复。要求 Python 3.12 及以上，通过 PyPI 发布，附基准对比与 checkpoint/绘图文档。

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

- GASearchCV 超参搜索与 GAFeatureSelectionCV 特征选择两类估计器
- 五种优化后端（DEAP 默认，scipy/nevergrad/cmaes/pymoo 可选 extras）
- 支持 checkpoint 恢复、早停与实时绘图
- 提供 cv_results_ 与 history 等拟合后检查接口

## 适用场景

- 参数组合过多导致穷举搜索代价过高时做超参调优
- 在限定特征数上限下为模型挑选特征子集
- 用统一接口在多个进化优化引擎间切换对比实验
- 搜索 sklearn pipeline 中的 transformer 与聚类器参数

## 场景标签

 · 领域:机器学习/模型调优

## 证据(README 行号)

> L10: **Hyperparameter tuning and feature selection for scikit-learn.**
> L11: Give ``GASearchCV`` or ``GAFeatureSelectionCV`` a model, a scorer and a budget.

## 星数曲线

```mermaid
xychart-beta
    title "rodrigo-arenas/Sklearn-genetic-opt 星数(近 10 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-23", "2026-12-02"]
    y-axis "stars" 389 --> 399
    line [390, 391, 390, 391, 393, 397, 398, 397, 398, 398]
```

2026-10-30 390 → 2026-12-02 398（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f08903cf1d79` · [字段定义](../../DATASET.md)*
