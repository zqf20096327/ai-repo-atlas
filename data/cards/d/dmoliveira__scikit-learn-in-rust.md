# dmoliveira/scikit-learn-in-rust

⭐ 111 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dmoliveira/scikit-learn-in-rust) · [官网](https://dmoliveira.github.io/scikit-learn-in-rust/) · 个人维护

**Rust 实现 scikit-learn 算法的机器学习教育实验项目**

个人实验性项目：用 Rust 重写 scikit-learn 算法以学习机器学习原理，覆盖 K-means、岭回归、SVM、随机森林、NMF、t-SNE 等大量估计器。以 Rust 库（sklearn_rust）形式发布，附带 cargo ml CLI 从 CSV 流式训练、预测与评分，支持检查点保存与增量更新；另提供可选 Python 绑定（本地编译，依赖 NumPy）。GitHub Pages 站点提供 3D 交互模型与十五个 notebook 实验。README 明确标注 Experimental，API 与数值结果可能变动。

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

- cargo add 引入的 Rust 库 sklearn_rust，含聚类/回归/分类/降维等估计器
- cargo ml CLI 支持从 CSV 训练、预测、评分与增量更新
- GitHub Pages 提供交互式 3D 模型与十五个 Rust/Python notebook 实验
- 可选 Python 绑定，支持 partial_fit 与 pickle 保存

## 适用场景

- 在浏览器中交互式学习 K-means、岭回归等算法的数学原理
- 用 cargo ml 对 CSV 数据做流式训练与预测实验
- 在 Rust 或 Python 项目中调用这些估计器并与 scikit-learn 结果对比

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: **Explore how machine learning works by building scikit-learn algorithms in Rust.**
> L16: the Rust implementation with scikit-learn on real data. This community-led
> L269: From the clone, run `uv pip install .` inside a virtual environment.

## 星数曲线

```mermaid
xychart-beta
    title "dmoliveira/scikit-learn-in-rust 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 33 --> 118
    line [40, 91, 102, 105, 106, 107, 108, 109, 110, 111]
```

2026-12-14 40 → 2027-01-01 111（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a659f02da357` · [字段定义](../../DATASET.md)*
