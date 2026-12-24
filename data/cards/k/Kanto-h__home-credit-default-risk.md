# Kanto-h/home-credit-default-risk

⭐ 7 · Jupyter Notebook · 推送 2026-12-12 · [GitHub](https://github.com/Kanto-h/home-credit-default-risk) · 个人维护

**Kaggle 房贷违约预测的分步复现教程工程**

面向 Kaggle Home Credit Default Risk 比赛的贷款违约预测项目，按三个 Jupyter notebook 递进展开：基线决策树、特征工程（异常标记、缺失值标记、五个新特征、多种子平均、置换重要性）、以及用 GridSearchCV 6 折交叉验证调参的梯度提升模型，验证 ROC-AUC 0.765。共享数据准备代码在 src/home_credit.py，数据文件需自行从 Kaggle 下载。适合学习表格类分类竞赛流程的机器学习练习者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段递进：基线→特征工程→调参梯度提升（ROC-AUC 0.765）
- 特征工程含异常/缺失值标记、多种子平均实验与置换重要性
- Logistic 回归、决策树、梯度提升三模型对比与 GridSearchCV 调参
- 记录关键发现，如 DAYS_EMPLOYED=365243 标记退休/失业客户

## 适用场景

- 学习 Kaggle 表格竞赛从基线到调参的完整流程
- 参考贷款违约数据的特征工程与异常处理做法
- 复现模型对比与交叉验证调参实验

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Predicting loan default for the Kaggle competition Home Credit Default Risk, step by step:
> L20: |`03_model_comparison.ipynb`|Logistic regression, decision tree and gradient boosting with default parameters, then

## 星数曲线

```mermaid
xychart-beta
    title "Kanto-h/home-credit-default-risk 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-14 7 → 2026-12-24 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `87faf9cdc87e` · [字段定义](../../DATASET.md)*
