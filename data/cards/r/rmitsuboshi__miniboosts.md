# rmitsuboshi/miniboosts

⭐ 58 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rmitsuboshi/miniboosts) · 个人维护

**Rust 提升算法库：实现并比较多种 boosting 算法**

用 Rust 编写的 boosting 算法集合库，通过 Booster/WeakLearner/Classifier 三个 trait 统一接口，可在不同实验间复用同一数据与弱学习器。收录 AdaBoost、ERLPBoost、GradientBoosting、BrownBoost 等二分类、多分类与回归算法，附决策树、朴素贝叶斯、RBF 等内置弱学习器；模型可经 serde 序列化保存，优化内核使用 Clarabel 而非 Gurobi。提供 crates.io 的 Rust crate 与 PyPI 的 Python 绑定（fit/predict 接口，兼容 sklearn 估计器），另有浏览器内 Playground。要求 Rust 1.85+，仅支持 -1/+1 二分类标签需映射。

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

- 21 种以上二分类 boosting 算法及多分类/回归变体，附论文出处
- 统一 Booster/WeakLearner/Classifier trait，支持自定义弱学习器与 booster 嵌套
- Python 绑定暴露 AdaBoostClassifier 等类，兼容自定义 sklearn 估计器
- 浏览器内 Playground 无需安装即可可视化训练过程

## 适用场景

- 在 Rust 项目中训练二分类/多分类/回归模型
- 用同一数据与弱学习器对比不同 boosting 算法的表现
- 通过 Python 的 sklearn 风格接口调用 boosting 算法

## 场景标签

 · 领域:机器学习/算法库

## 证据(README 行号)

> L3: MiniBoosts is a Rust library for implementing and comparing boosting algorithms.
> L142: |`AdaBoost`|[Freund and Schapire][adaboost]|
> L83: through classes such as `AdaBoostClassifier`, with `fit(X, y)`, `predict(X)`,

## 星数曲线

```mermaid
xychart-beta
    title "rmitsuboshi/miniboosts 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-26"]
    y-axis "stars" 56 --> 59
    line [57, 58, 58]
```

2026-11-27 57 → 2026-12-26 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `30e87d4ba8a3` · [字段定义](../../DATASET.md)*
