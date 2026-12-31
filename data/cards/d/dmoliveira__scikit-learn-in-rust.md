# dmoliveira/scikit-learn-in-rust

⭐ 110 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dmoliveira/scikit-learn-in-rust) · [官网](https://dmoliveira.github.io/scikit-learn-in-rust/) · 个人维护

**用 Rust 复现 scikit-learn 算法的机器学习教育项目**

以浏览器交互方式教授机器学习实现的项目：在 Rust 中重建 scikit-learn 类算法（K-means、岭回归、DBSCAN、随机森林、SVM、MLP 等约 100 个估计器），提供 15 个 Jupyter 风格笔记本、Three.js 3D 模型演示、CLI 训练命令与可选 Python 绑定。学习者可在浏览器修改参数观察预测变化，并对比 Rust 与 scikit-learn 在真实数据上的结果。项目自标为实验状态，API 与数值结果可能变化；完整目录与部分估计器需安装 OpenBLAS。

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

- 在浏览器中交互探索约 100 个估计器的 3D 模型与笔记本，无需安装
- 提供 cargo ml CLI：从 CSV 训练、评分、预测并支持流式/在线更新与 serde 检查点
- 可选 Python 绑定（uv pip install），复用 NumPy 接口习惯
- Rust 与 Python 双语对照示例便于对比实现细节

## 适用场景

- 零安装地在浏览器里动手理解 K-means、岭回归等算法原理
- 学习如何用 Rust 实现并对照 scikit-learn 验证数值结果
- 用 CLI 对 CSV 数据做流式训练、预测与增量更新
- 通过 Python 绑定在现有 NumPy 工作流中试用 Rust 估计器

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: **Explore how machine learning works by building scikit-learn algorithms in Rust.**
> L154: In a Rust project, run `cargo add --git https://github.com/dmoliveira/scikit-learn-in-rust scikit-learn-in-rust`.

## 星数曲线

```mermaid
xychart-beta
    title "dmoliveira/scikit-learn-in-rust 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 33 --> 117
    line [40, 91, 102, 105, 106, 107, 108, 109, 110, 110]
```

2026-12-14 40 → 2026-12-31 110（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `034eafd68d59` · [字段定义](../../DATASET.md)*
