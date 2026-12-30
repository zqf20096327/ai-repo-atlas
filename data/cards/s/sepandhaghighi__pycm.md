# sepandhaghighi/pycm

⭐ 1,509 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sepandhaghighi/pycm) · [官网](http://pycm.io) · 个人维护

**面向数据科学家的 Python 多分类混淆矩阵评估库**

用 Python3 编写的多分类混淆矩阵库，支持从数据向量或直接矩阵两种输入构建混淆矩阵，用于分类模型的事后评估，提供大量类级与整体统计指标。功能涵盖：阈值激活、从文件加载（.obj）、样本权重、矩阵转置与重标签、TP/TN/FP/FN 索引定位、转 NumPy 数组、合并多个混淆矩阵（mini-batch 学习）、Matplotlib/Seaborn 绘图，以及 ROC/PR/Precision/Recall/F1 曲线计算（One vs. Rest 二值化扩展）。另提供基于数据集特征（平衡性、二/多分类）的参数推荐和混淆矩阵比较评分。安装支持 PyPI、源码、Conda 与 MATLAB 调用；绘图需可选依赖 Matplotlib(>=3.0.0) 或 Seaborn(>=0.9.1)。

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

- 支持向量输入与直接矩阵输入两种混淆矩阵构建方式
- 提供 ROC/PR/Precision/Recall/F1 曲线及类级最优阈值计算（One vs. Rest 扩展到多分类）
- 按数据集平衡性/二分类/多分类特征推荐评估参数
- 支持混淆矩阵合并（mini-batch）与多矩阵比较评分

## 适用场景

- 分类模型训练后计算各类别与整体评估指标
- 绘制多分类混淆矩阵热力图与评估曲线
- mini-batch 学习中合并分批得到的混淆矩阵
- 不平衡或多分类数据集下选择合适的评估参数

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: PyCM is a multi-class confusion matrix library written in Python that supports both input data vectors and direct m
> L14: PyCM is the swiss-army knife of confusion matrices, targeted mainly at data scientists that need a broad array of m

## 星数曲线

```mermaid
xychart-beta
    title "sepandhaghighi/pycm 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-30"]
    y-axis "stars" 1505 --> 1510
    line [1507, 1506, 1507, 1506, 1507, 1508, 1509, 1509]
```

2026-12-01 1,507 → 2026-12-30 1,509（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6b90dc6df264` · [字段定义](../../DATASET.md)*
