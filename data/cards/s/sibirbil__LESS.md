# sibirbil/LESS

⭐ 24 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/sibirbil/LESS) · [官网](https://less.readthedocs.io/en/latest/getting_started.html) · 组织维护

**在子集上训练局部估计器并堆叠的监督学习算法库**

LESS（Learning with Subset Stacking）是一个监督学习算法：在给定数据集的多个子集上训练许多局部估计器，再将它们的预测传递给一个全局估计器。支持分类与回归，提供 scikit-learn 风格的用法（示例使用 make_regression、train_test_split、mean_squared_error）。默认采用欧氏距离结合 RBF 核，README 建议训练前对输入特征做缩放或归一化。算法论文的实验复现材料在 LESSResults 仓库中，结果基于 less-learn 0.5.0。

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

- 在数据子集上训练局部估计器、由全局估计器堆叠预测
- 支持分类与回归，示例采用 sklearn 风格 API
- 默认使用欧氏距离加 RBF 核，建议预先缩放特征
- 论文实验脚本、日志与图表存于 LESSResults 仓库

## 适用场景

- 对表格数据做分类或回归建模
- 基于子集选择的堆叠集成实验
- 复现论文中的机器学习实验结果

## 场景标签

 · 领域:机器学习/算法库

## 证据(README 行号)

> L3: LESS is a supervised learning algorithm that is based on training many local estimators on subsets of a given datase
> L10: pip install less-learn

## 星数曲线

```mermaid
xychart-beta
    title "sibirbil/LESS 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-23 24 → 2026-12-22 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `250373611e91` · [字段定义](../../DATASET.md)*
