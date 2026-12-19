# Pushp-Kharat1/DRB

⭐ 73 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Pushp-Kharat1/DRB) · [官网](https://pkboost.vercel.app/) · 个人维护

**面向不平衡数据的 Rust 原生梯度提升库**

DRB（原名 PKBoost）以 Rust 实现直方图梯度提升，结合 Shannon 熵引导与类不平衡处理工具，并提供仍在验证中的数据漂移监测与自适应重训练组件；支持二分类、one-vs-rest 多分类与回归，含缺失值中位数填补与 Rayon 并行训练。提供 Python（scikit-learn 兼容接口，PyPI 包名仍为 pkboost）与 Rust crate 两种使用方式。beta 包 drb-rs 计划于 2027 年 1 月发布，基准数据届时公布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 直方图梯度提升 + Shannon 熵引导，支持类权重与 ROC-AUC/PR-AUC 指标
- 二分类、one-vs-rest 多分类、多损失回归三种任务
- 实验性漂移监测与自适应重训练
- Python sklearn 接口与 Rust crate 双入口，Rayon 并行训练

## 适用场景

- 对类别不平衡数据（如欺诈检测）做分类建模
- 数据分布随时间变化的场景下尝试漂移响应
- 在 Rust 项目中直接调用梯度提升训练与推理

## 场景标签

 · 领域:机器学习/结构化数据建模

## 证据(README 行号)

> L7: A Rust-native gradient boosting project for imbalanced data and changing distributions.
> L18: DRB combines histogram-based gradient boosting with Shannon entropy guidance, class-imbalance tools, and experiment

## 星数曲线

```mermaid
xychart-beta
    title "Pushp-Kharat1/DRB 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-12-18 73 → 2026-12-19 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `938ee7fc62d8` · [字段定义](../../DATASET.md)*
