# dmoliveira/scikit-learn-in-rust

⭐ 105 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/dmoliveira/scikit-learn-in-rust) · [官网](https://dmoliveira.github.io/scikit-learn-in-rust/) · 个人维护

**用 Rust 重实现 scikit-learn 算法的个人实验性学习项目**

作者为研究机器学习原理，用 Rust 重实现 scikit-learn 的算法并公开源码。除 Rust 库（导入名 sklearn_rust）外，还提供 CLI 工具（cargo ml 支持从 CSV 训练/评分/预测/增量更新）、可选 Python 绑定（uv pip 安装，NumPy 为唯一必需运行时依赖），以及在 GitHub Pages 浏览器中运行的交互式 playbook：3D 模型展示、Rust notebook 与动手实验。项目状态为实验性，API 与数值行为仍在演进，完整目录与站点构建需要 OpenBLAS，浏览器检查使用 Chrome/Chromium。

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

- 以 Rust 库、cargo ml CLI、Python 绑定三种形态提供估计器
- 流式/partial_fit 支持：Ridge、SGD 系列、MiniBatchKMeans 等
- GitHub Pages 交互式 playbook：3D 模型与可修改输入的 notebook
- 稠密与 CSR 稀疏输入的最小二乘/坐标下降实现

## 适用场景

- 对照 Rust 与 Python 实现来学习算法内部机制
- 在命令行对 CSV 数据做流式回归或聚类预测
- 在浏览器里交互式调整参数观察模型行为

## 场景标签

 · 领域:机器学习/教育

## 证据(README 行号)

> L14: **A personal, experimental Rust project for studying how machine learning works.**
> L15: I’m reimplementing scikit-learn algorithms in Rust to understand the math,
> L130: In a Rust project, run `cargo add --git https://github.com/dmoliveira/scikit-learn-in-rust scikit-learn-in-rust`.

## 星数曲线

```mermaid
xychart-beta
    title "dmoliveira/scikit-learn-in-rust 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 34 --> 111
    line [40, 91, 102, 105]
```

2026-12-14 40 → 2026-12-18 105（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6a9005c3e0ec` · [字段定义](../../DATASET.md)*
