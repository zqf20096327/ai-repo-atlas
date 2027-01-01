# thieu1995/X-ANFIS

⭐ 18 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/thieu1995/X-ANFIS) · [官网](https://x-anfis.readthedocs.io) · 个人维护

**给ML研究者提供6种训练方式的ANFIS模糊神经网络库**

基于 PyTorch 与 Scikit-Learn 的自适应神经模糊推理系统（ANFIS）Python 库，提供经典混合训练、全可微梯度训练、元启发式训练、堆叠模糊层、K-means 规则选择与在线递归最小六种模型类别，覆盖回归与分类任务。采用面向对象模块化架构，兼容 scikit-learn 的 fit/predict/score API 及 GridSearchCV、Pipeline；支持自定义隶属函数、训练策略与模型结构，依赖 MEALPY 与 PerMetrics，通过 PyPI 安装。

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

- 6 种 ANFIS 模型类别（经典/梯度/元启发式/深度/K-means/在线）
- Scikit-Learn API 兼容，支持 GridSearchCV 与 Pipeline
- 梯度优化器（SGD/Adam/AdamW 等）与元启发式优化器（GA/PSO/ACO 等）
- 可自定义隶属函数、规则数、正则化与训练方法

## 适用场景

- 对表格数据训练模糊神经网络做分类或回归
- 用 GridSearchCV/Pipeline 将 ANFIS 纳入交叉验证对比实验
- 用 GA/PSO 等元启发式算法替代梯度训练 ANFIS
- 通过 partial_fit 对流式数据做在线学习

## 场景标签

 · 领域:机器学习库

## 证据(README 行号)

> L15: **X-ANFIS** is a Python library offering a powerful and extensible implementation of Adaptive Neuro-Fuzzy Inference
> L29: - **Scikit-Learn API:** `.fit()`, `.predict()`, `.score()` and compatible with `GridSearchCV`, `Pipeline`, etc.
> L60: X-ANFIS 1.2 requires Python 3.8+, MEALPY 3.1.0+ and PerMetrics 2.2.0+.

## 星数曲线

```mermaid
xychart-beta
    title "thieu1995/X-ANFIS 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-31 18 → 2027-01-01 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `beb3d8bdf227` · [字段定义](../../DATASET.md)*
