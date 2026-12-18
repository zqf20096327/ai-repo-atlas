# dmoliveira/scikit-learn-in-rust

⭐ 105 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/dmoliveira/scikit-learn-in-rust) · [官网](https://dmoliveira.github.io/scikit-learn-in-rust/) · 个人维护

**用 Rust 逐步实现 scikit-learn 算法的实验性学习项目**

个人实验性项目，通过用 Rust 构建 scikit-learn 算法来学习机器学习原理。提供 Rust 库（导入名 sklearn_rust）、CLI（cargo ml 的 fit/predict/score/update/forecast 等子命令）、可选 Python 绑定（uv pip install 本地构建），以及在 GitHub Pages 上的交互式 3D 模型与 Jupyter notebook 课程，可在浏览器中修改参数观察模型行为。状态标注为 Experimental，API 与数值结果可能变化；完整目录与站点构建需要 OpenBLAS，浏览器检查依赖 Chrome/Chromium。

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

- 覆盖聚类、线性模型、SVM、树模型、神经网络等大量估计器的 Rust 实现
- cargo ml CLI 支持从 CSV 训练、预测、评分、增量更新与检查点保存
- 可选 Python 绑定，支持 partial_fit、pickle 保存与流式训练
- GitHub Pages 提供 3D 模型画廊与 15 个可交互 Jupyter notebook

## 适用场景

- 通过动手实现算法理解机器学习内部机制
- 在浏览器中交互式探索 K-means、PCA 等模型行为
- 用 Rust 或 Python 在流式数据上做增量训练实验

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: **Explore how machine learning works by building scikit-learn algorithms in Rust.**
> L154: In a Rust project, run `cargo add --git https://github.com/dmoliveira/scikit-learn-in-rust scikit-learn-in-rust`.
> L178: cargo ml fit ridge cli/examples/trips.csv target/trips.json --target minutes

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fa12edd49f8a` · [字段定义](../../DATASET.md)*
