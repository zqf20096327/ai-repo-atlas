# Hazrat-Ali9/Water_Potability_Check_ML

⭐ 73 · Python · 推送 2026-12-21 · [GitHub](https://github.com/Hazrat-Ali9/Water_Potability_Check_ML) · [官网](https://huggingface.co/spaces/Hazrat-Ali9/Water_Potability_Check_ML) · 个人维护

**基于水质理化指标预测饮用水是否安全的机器学习项目**

使用 Kaggle 水质数据集（pH、硬度、溶解 solids、氯胺、硫酸盐、电导率、有机碳、三卤甲烷、浊度 9 个特征）训练分类模型，预测水体是否可饮用。对比逻辑回归（含/不含多项式特征工程）、随机森林、梯度提升、KNN 等算法，按 accuracy、precision、recall、F1 选出最终模型，最终采用带多项式特征工程的逻辑回归。含数据预处理（缺失值处理、归一化、训练测试划分）流程，并在 Colab 提供测试环节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对比 5 类以上机器学习算法并按多指标选型
- 9 个理化特征预测 Potability（0/1）
- 提供 Colab 测试链接
- 最终模型为带多项式特征工程的逻辑回归

## 适用场景

- 根据水质检测参数判断水是否适合饮用
- 学习完整的机器学习分类项目流程
- 复现 Kaggle 水质数据集的分类实验

## 场景标签

 · 领域:机器学习/公共卫生数据分析

## 证据(README 行号)

> L7: This project predicts the **potability of Water** using machine learning models.
> L8: After experimenting with multiple algorithms (Logistic Regression, Random Forest, Gradient Boosting, KNN, etc.), the
> L40:  - Selected model: **[Logistic Regression With Plolynominal Feature Engineering]**

## 星数曲线

```mermaid
xychart-beta
    title "Hazrat-Ali9/Water_Potability_Check_ML 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 36 --> 76
    line [39, 40, 41, 44, 45, 46, 47, 48, 57, 59, 64, 65, 67, 68, 69, 70, 71, 72, 73, 73]
```

2026-11-23 39 → 2026-12-22 73（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `eb491fc14e3d` · [字段定义](../../DATASET.md)*
