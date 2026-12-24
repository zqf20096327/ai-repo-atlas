# KhiopsML/khiops-python

⭐ 19 · Python · BSD-3-Clause-Clear · 推送 2026-12-16 · [GitHub](https://github.com/KhiopsML/khiops-python) · [官网](https://khiops.org) · 组织维护

**面向数据科学者的 Khiops AutoML 套件 Python 接口**

Khiops AutoML 套件的官方 Python 库，用于以 Python 方式构建监督模型（分类器、回归器、编码器）与无监督模型（协同聚类）。提供两种使用方式：khiops.core 模块按原生方式处理字典文件与表格数据文件；khiops.sklearn 模块以 Scikit-Learn 估计器对象接入，支持 Pandas DataFrame 与 NumPy 数组输入。要求 Python >=3.11、Pandas >=2.3.3、Scikit-Learn >=1.7.2，由 Orange Innovation 团队开发，采用 BSD 3-Clause-clear 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | BSD-3-Clause-Clear |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- khiops.core 原生接口：字典文件 + 表格数据文件输入
- khiops.sklearn 兼容 Scikit-Learn 估计器、Pandas/NumPy 输入
- 支持监督模型（分类/回归/编码）与无监督协同聚类
- conda、pip、uv 多种安装途径，Linux/Windows 均有说明

## 适用场景

- 在 Python 数据科学流程中训练分类与回归模型
- 对表格数据做协同聚类等无监督分析
- 以 Scikit-Learn 估计器方式集成到现有 ML 管线

## 场景标签

 · 领域:机器学习/AutoML

## 证据(README 行号)

> L6: Khiops is a robust AutoML suite for constructing supervised models (classifiers, regressors and
> L11: - with the module `khiops.sklearn`: To use Khiops with Scikit-Learn estimator objects (Pandas

## 星数曲线

```mermaid
xychart-beta
    title "KhiopsML/khiops-python 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `64b57c1723fe` · [字段定义](../../DATASET.md)*
