# artefactory/woodtapper

⭐ 49 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/artefactory/woodtapper) · [官网](https://artefactory.github.io/woodtapper/) · 组织维护

**面向科研用户的可解释树集成 Python 工具箱**

基于 scikit-learn 决策树集成的 Python 工具箱，提供三个模块：规则抽取（从树集成生成由特征与阈值构成的规则估计器，基于 SIRUS 方法）、公平性约束梯度提升（OT-FairBoost，通过 Wasserstein 距离惩罚在训练目标中纳入人口公平性，依赖 LightGBM/XGBoost 或纯 scikit-learn）、基于样本的解释（返回与预测最相似的代表性样本）。包含编译的 Cython 组件，与 scikit-learn 1.6.1 绑定。有同行评审论文与预印本支持。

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

- 从树集成抽取规则生成可解释估计器（SIRUS）
- OT-FairBoost 二阶树提升在训练目标中加入公平性惩罚
- 基于样本的解释模块返回最相似代表性样本
- 提供 PyPI 预编译 wheel 与源码构建两种安装方式

## 适用场景

- 对表格数据分类/回归模型做规则化解释
- 在训练中引入人口统计公平性约束的梯度提升
- 为预测结果寻找代表性相似样本辅助归因

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: *User-friendly Python toolbox for interpreting and manipulating decision tree ensembles from scikit-learn*
> L18: - Fairness-Constrained Gradient Boosting: A second-order tree-boosting implementation that directly incorporates de
> L38: > WoodTapper includes a compiled Cython component that depends on the binary interface of `scikit-learn`. If `sciki

## 星数曲线

```mermaid
xychart-beta
    title "artefactory/woodtapper 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-17", "2026-12-19"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-11-20 47 → 2026-12-19 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ea969efb58d4` · [字段定义](../../DATASET.md)*
