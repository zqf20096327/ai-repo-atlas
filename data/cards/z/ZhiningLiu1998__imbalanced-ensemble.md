# ZhiningLiu1998/imbalanced-ensemble

⭐ 428 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ZhiningLiu1998/imbalanced-ensemble) · [官网](https://imbalanced-ensemble.readthedocs.io) · 个人维护 · 中文 README

**类别不平衡/长尾分类的集成学习 Python 工具库**

IMBENS（导入名 imbens）是面向类别不平衡学习的 Python 库，支持快速实现、评估与比较不平衡分类方案；内置 30+ 算法，覆盖欠采样（选择/生成式）、过采样（SMOTE 及变体）、代价敏感学习（如 AdaCost）及集成方法（SMOTEBagging、RUSBoost、SelfPacedEnsemble 等）。基于 scikit-learn 设计原则构建，提供统一 API、joblib 并行、交互式训练日志、可视化器与多类扩展，最初基于 imbalanced-learn 开发，现已独立演进且不再依赖它。安装方式为 pip 或源码克隆。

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

- 内置 30+ 类别不平衡分类算法（欠采样/过采样/代价敏感/集成）
- scikit-learn 风格统一 API，兼容 sklearn 生态工具
- joblib 并行化与可定制交互式训练日志
- ImbalancedEnsembleVisualizer 支持多模型性能对比可视化

## 适用场景

- 处理 fraud detection 等类别不平衡的分类任务
- 对比多种不平衡学习方法的基准测试
- 将二分类不平衡技术扩展到多分类场景

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L72: ***IMBENS* (imported as `imbens`) is an extensible Python library for quick implementation, evaluation, and compari
> L73: Currently, IMBENS includes **30+** algorithms for class-imbalanced classification, including under-sampling (select

## 星数曲线

```mermaid
xychart-beta
    title "ZhiningLiu1998/imbalanced-ensemble 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 426 --> 431
    line [430, 428, 427, 428, 428]
```

2026-11-20 430 → 2026-12-19 428（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `b7b3e67f13e8` · [字段定义](../../DATASET.md)*
