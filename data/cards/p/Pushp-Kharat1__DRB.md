# Pushp-Kharat1/DRB

⭐ 75 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Pushp-Kharat1/DRB) · [官网](https://pkboost.vercel.app/) · 个人维护

**面向不平衡数据的 Rust 原生梯度提升库**

Rust 实现的梯度提升项目，面向不平衡数据与分布变化场景：直方图梯度提升结合香农熵引导与类别不平衡工具，支持二分类、one-vs-rest 多分类与回归，数值缺失值在中值分箱时插补，训练路径基于 Rayon 并行。通过 PyPI 包（sklearn 接口）与 Rust crate 提供。更名自 PKBoost，crate 名与 Python 导入名仍保留 pkboost；漂移适应为实验性、仍在验证中，正式 beta 计划于 2027 年 1 月发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直方图梯度提升 + 类别权重，提供 ROC-AUC/PR-AUC 指标
- one-vs-rest 多分类与多损失回归
- 实验性数据漂移监测与自适应重训练
- Rayon 并行训练路径，Rust 与 Python 双入口

## 适用场景

- 欺诈检测等类别不平衡数据的分类建模
- 数据分布可能变化场景下的实验性漂移适应
- 在 Python 中以 sklearn 接口调用 Rust 训练速度的梯度提升模型

## 场景标签

 · 领域:机器学习/结构化数据建模

## 证据(README 行号)

> L18: DRB combines histogram-based gradient boosting with Shannon entropy guidance, class-imbalance tools, and experiment
> L32: |Binary classification|Histogram-based boosting, class weighting, and ROC-AUC/PR-AUC metrics|

## 星数曲线

```mermaid
xychart-beta
    title "Pushp-Kharat1/DRB 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 72 --> 76
    line [73, 74, 75, 75]
```

2026-12-18 73 → 2026-12-29 75（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ee78c5c7af10` · [字段定义](../../DATASET.md)*
