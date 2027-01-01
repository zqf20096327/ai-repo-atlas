# ThomasBury/arfs

⭐ 146 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ThomasBury/arfs) · 个人维护

**为数据科学家提供全相关特征选择的 Python 库**

ARFS 是一个 Python 特征选择库，实现多种 All Relevant Feature Selection 方法：Leshy（基于 Boruta/BorutaPy）、BoostAGroota（基于 BoostARoota）、GrootCV（用 LightGBM SHAP 跨折对比打乱副本的重要性）、MRMR 与 Lasso 选择，并支持数值分箱与类别变量成组保留的树预处理。以可复现的 sklearn 式管线组织编码器、选择器与模型，提供 PyPI 安装、教程文档与回归/分类示例。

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

- 提供 Leshy、BoostAGroota、GrootCV 等多种全相关选择方法
- GrootCV 使用 LightGBM SHAP 贡献跨折对比打乱副本
- 支持 MRMR、Lasso、group lasso 与逐步选择
- 可复现管线：克隆后以相同配置与种子重拟合

## 适用场景

- 回归或分类建模前筛选全相关特征
- 为类别变量学习数值分箱与分组
- 构建从编码到选择到建模的可复现管线

## 场景标签

 · 领域:机器学习/特征工程

## 证据(README 行号)

> L1: # ARFS feature selection
> L36: GrootCV uses LightGBM to compare each predictor's importance with shuffled
> L83: GrootCV compares LightGBM SHAP contributions across folds.

## 星数曲线

```mermaid
xychart-beta
    title "ThomasBury/arfs 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2027-01-01"]
    y-axis "stars" 144 --> 147
    line [145, 146, 146]
```

2026-12-02 145 → 2027-01-01 146（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e45167f764c7` · [字段定义](../../DATASET.md)*
