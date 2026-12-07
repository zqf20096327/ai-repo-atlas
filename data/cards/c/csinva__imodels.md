# csinva/imodels

⭐ 1,631 · Jupyter Notebook · MIT · 推送 2026-12-05 · [GitHub](https://github.com/csinva/imodels) · [官网](https://csinva.io/imodels) · 个人维护

**给数据科学者的可解释预测建模 Python 库，兼容 sklearn**

imodels 提供 20 余种可解释模型的统一接口，涵盖规则集（RuleFit/Skope）、规则列表（贝叶斯/贪心）、规则树（CART/C4.5/TAO）、稀疏线性模型、风险分数、GAM 及 FIGS 等，均为 sklearn 兼容估计器，通过 fit/predict 使用并支持 pipeline 与网格搜索。支持多类与二分类、回归任务，规则以 DataFrame 形式导出（get_rules），并提供层次收缩等后处理包装器、AutoML 与蒸馏包装器。pip 安装；部分模型需 numba 或 xgboost 等额外依赖。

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

- 20+ 种可解释模型统一 sklearn 接口（fit/predict/predict_proba）
- get_rules() 将规则模型输出为 pandas DataFrame 便于检查
- 层次收缩、蒸馏、AutoML 三类包装器
- 树模型支持 dtreeviz 可视化与 feature_importances_

## 适用场景

- 在需要模型可解释的场景训练分类/回归模型替代黑盒模型
- 从临床数据推导决策规则
- 对已训练的树模型做后收缩正则与规则检查

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: 	Python package for concise, transparent, and accurate predictive modeling.
> L14: Modern machine-learning models are increasingly complex, often making them difficult to interpret. This package pro

## 星数曲线

```mermaid
xychart-beta
    title "csinva/imodels 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-18", "2026-11-21", "2026-11-23", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1628 --> 1633
    line [1629, 1630, 1631, 1632, 1631, 1630, 1631, 1631]
```

2026-11-07 1,629 → 2026-12-07 1,631（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ad9573bf1edf` · [字段定义](../../DATASET.md)*
