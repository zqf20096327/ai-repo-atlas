# ThomasBury/arfs

⭐ 146 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ThomasBury/arfs) · 个人维护

**给 ML 从业者的全相关特征选择 Python 库**

ARFS 提供 All Relevant Feature Selection 方法的 Python 实现，包含 Leshy、BoostAGroota、GrootCV（基于 LightGBM SHAP 贡献与打乱副本比较特征重要性）以及 MRMR、Lasso、逐步选择等方法，并支持树预处理离散化（autobinning）。以可复现的 sklearn 风格流水线形式组织编码器、选择器与模型，支持回归、分类及时间序列评估等场景。通过 PyPI 安装，提供教程文档。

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

- Leshy/BorutaPy、BoostAGroota、GrootCV 等全相关特征选择方法
- GrootCV 使用 LightGBM 跨折比较 SHAP 贡献
- MRMR、Lasso、组 Lasso、逐步选择与树预处理离散化
- 可复现的 sklearn 风格流水线（fit/clone/固定种子）

## 适用场景

- 建模前筛除噪声列、保留全部相关预测变量
- 为回归或分类任务比较特征选择方法
- 对类别变量做整体保留/剔除的选择
- 数值分箱与类别合并的预处理学习

## 场景标签

 · 领域:机器学习/特征工程

## 证据(README 行号)

> L1: # ARFS feature selection
> L36: GrootCV uses LightGBM to compare each predictor's importance with shuffled
> L83: GrootCV compares LightGBM SHAP contributions across folds.

## 星数曲线

```mermaid
xychart-beta
    title "ThomasBury/arfs 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 145 --> 147
    line [146, 146]
```

2026-12-03 146 → 2027-01-02 146（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `84b2d01d4b68` · [字段定义](../../DATASET.md)*
