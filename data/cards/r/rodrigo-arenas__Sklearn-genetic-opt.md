# rodrigo-arenas/Sklearn-genetic-opt

⭐ 398 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/rodrigo-arenas/Sklearn-genetic-opt) · [官网](https://sklearngeneticopt.rodrigo-arenas.com) · 个人维护

**为 scikit-learn 提供遗传算法超参调优与特征选择的库**

提供 GASearchCV 与 GAFeatureSelectionCV 两个估计器：给定模型、评分器和预算后，以交叉验证评估候选配置或特征子集，重拟合最优解并支持对新数据调用 predict。默认集成 DEAP 优化器，另可通过 pip extras 启用 SciPy、Nevergrad、CMA-ES、pymoo 四个后端，五个引擎均支持实时绘图、早停与从已完成代数恢复。要求 Python 3.12+，以 PyPI 包发布，附 MIT 许可。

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
- 5 个可切换优化后端（DEAP/SciPy/Nevergrad/CMA-ES/pymoo），经 optimizer_backend 参数更换
- 支持实时绘图、早停、checkpoint 恢复与 cv_results_/history 结果检查
- 可调优 transformers 与 clusterers，支持嵌套搜索与 log-uniform 分布

## 适用场景

- 参数组合过多导致网格搜索代价过高时做超参调优
- 为模型筛选并限制使用的特征列数量
- 在同一实验中对比不同优化引擎的搜索结果
- 科研工作中引用特定版本的调优软件

## 场景标签

 · 领域:机器学习/自动调优

## 证据(README 行号)

> L10: **Hyperparameter tuning and feature selection for scikit-learn.**
> L79: DEAP is included by default. Four additional engines are available as extras.
> L114: Each optional engine has a pip extra with the same name. All five support

## 星数曲线

```mermaid
xychart-beta
    title "rodrigo-arenas/Sklearn-genetic-opt 星数(近 5 点)"
    x-axis ["2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-12-15"]
    y-axis "stars" 396 --> 399
    line [397, 398, 397, 398, 398]
```

2026-11-16 397 → 2026-12-15 398（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `35aeae797063` · [字段定义](../../DATASET.md)*
