# dmoliveira/scikit-learn-in-rust

⭐ 106 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/dmoliveira/scikit-learn-in-rust) · [官网](https://dmoliveira.github.io/scikit-learn-in-rust/) · 个人维护

**用 Rust 重现 scikit-learn 算法的实验性机器学习学习项目**

以教学为目的、用 Rust 实现 scikit-learn 风格算法的实验性项目：提供 Rust 库（导入名 sklearn_rust）、cargo ml 命令行（fit/score/predict/update/forecast/聚类）与可选 Python 绑定，支持岭回归、朴素贝叶斯、K-means、SVM、MLP 等估计器与在线 partial_fit、JSON checkpoint 续训。GitHub Pages 站点提供 3D 模型、Rust notebook 与 Python 对照示例。README 声明项目处于实验状态，API 与数值结果可能变化。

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

- 提供 Rust 库、cargo ml CLI 与可选 Python 绑定三种使用方式
- 支持流式/在线学习：partial_fit 与 JSON checkpoint 保存续训
- GitHub Pages 提供交互式 3D 模型与 15 个 Rust notebook
- 覆盖聚类、分类、回归、降维、异常检测等多类估计器

## 适用场景

- 在浏览器中交互式学习 K-means、PCA 等算法的原理
- 用 Rust 从零实现并与 scikit-learn 在真实数据上对照
- 用 cargo ml 命令行从 CSV 训练并做预测/聚类/预测下一读数

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: **Explore how machine learning works by building scikit-learn algorithms in Rust.**
> L163: use sklearn_rust::{array, linear_model::RidgeStats};
> L178: cargo ml fit ridge cli/examples/trips.csv target/trips.json --target minutes

## 星数曲线

```mermaid
xychart-beta
    title "dmoliveira/scikit-learn-in-rust 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 34 --> 112
    line [40, 91, 102, 105, 106, 106]
```

2026-12-14 40 → 2026-12-21 106（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aab8f5030d7c` · [字段定义](../../DATASET.md)*
