# dmoliveira/scikit-learn-in-rust

⭐ 109 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/dmoliveira/scikit-learn-in-rust) · [官网](https://dmoliveira.github.io/scikit-learn-in-rust/) · 个人维护

**用 Rust 复现 scikit-learn 算法的实验性机器学习教学项目**

以学习为目的、用 Rust 逐步实现 scikit-learn 算法的实验性项目：提供可在浏览器交互的 GitHub Pages 课程（3D 模型、Rust notebook、动手实验）、Rust 库（import 为 sklearn_rust）、cargo ml 命令行工具（fit/score/predict/update/inspect/forecast）以及可选 Python 绑定。项目自述为实验状态，API 与数值结果可能变化；完整目录与站点构建需 OpenBLAS，浏览器检查需 Chrome/Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 实现的岭回归、K-means、朴素贝叶斯、SVM、随机森林、NMF 等 scikit-learn 算法族
- GitHub Pages 上的交互式 3D 模型与十五个可运行 Rust notebook
- cargo ml CLI 支持从 CSV 训练、流式/在线更新与检查点保存（serde 特性）
- 可选 Python 绑定，默认构建含 MLP、IsolationForest、SVM 等

## 适用场景

- 通过动手实现来理解机器学习算法的数学原理
- 在浏览器中交互式探索模型参数如何改变预测
- 用命令行对 CSV 数据做训练、预测与在线更新
- 在 Rust 项目中以 sklearn_rust 库调用估计器

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: **Explore how machine learning works by building scikit-learn algorithms in Rust.**
> L154: In a Rust project, run `cargo add --git https://github.com/dmoliveira/scikit-learn-in-rust scikit-learn-in-rust`.
> L269: From the clone, run `uv pip install .` inside a virtual environment.

## 星数曲线

```mermaid
xychart-beta
    title "dmoliveira/scikit-learn-in-rust 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 34 --> 115
    line [40, 91, 102, 105, 106, 107, 108, 109, 109]
```

2026-12-14 40 → 2026-12-27 109（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f4868b5d4bbc` · [字段定义](../../DATASET.md)*
