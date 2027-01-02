# dmoliveira/scikit-learn-in-rust

⭐ 111 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dmoliveira/scikit-learn-in-rust) · [官网](https://dmoliveira.github.io/scikit-learn-in-rust/) · 个人维护

**Rust 复刻 scikit-learn 算法的实验性机器学习教育库**

以 Rust 重新实现 scikit-learn 风格的机器学习算法（聚类、回归、分类、SVM、神经网络等），供边做边学。提供浏览器交互式 notebook 与 3D 模型（GitHub Pages，无需安装）、CLI（cargo ml 的 fit/predict/score/update 等流式训练命令）、Rust 库及可选 Python 绑定（uv pip 安装，NumPy 必需，OpenBLAS 可选解锁高斯混合等特性）。项目自标 Experimental，API 与数值结果可能变动。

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

- 十五个可在浏览器直接运行的交互式 notebook 与 Three.js 3D 模型实验
- cargo ml CLI 支持从 CSV 流式训练、预测、评分与断点续训（serde checkpoint）
- Rust 库与可选 Python 绑定双入口，实现岭回归、K-means、SVM、MLP 等数十种估计器
- cargo xtask 提供站点构建、notebook 校验等工程化工具链

## 适用场景

- 通过亲手改参数、跑 notebook 理解各机器学习算法的原理
- 在 Rust 项目中以 sklearn_rust 库做分类、聚类或回归实验
- 用 CLI 对 CSV 数据做流式训练与预测

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: **Explore how machine learning works by building scikit-learn algorithms in Rust.**
> L154: In a Rust project, run `cargo add --git https://github.com/dmoliveira/scikit-learn-in-rust scikit-learn-in-rust`.
> L269: From the clone, run `uv pip install .` inside a virtual environment.

## 星数曲线

```mermaid
xychart-beta
    title "dmoliveira/scikit-learn-in-rust 星数(近 11 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 118
    line [40, 91, 102, 105, 106, 107, 108, 109, 110, 111, 111]
```

2026-12-14 40 → 2027-01-02 111（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9b4b58d13584` · [字段定义](../../DATASET.md)*
