# rmitsuboshi/miniboosts

⭐ 58 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/rmitsuboshi/miniboosts) · 个人维护

**Rust 提升算法库：实现与比较多种 boosting 分类器**

以 Rust crate 和可选 Python 绑定发布的提升算法集合，实现 AdaBoost、ERLPBoost、GradientBoosting 等 20 种 booster，并内置决策树、RBF、朴素贝叶斯等弱学习器；各算法共享 Booster/WeakLearner/Classifier trait，可在同一数据与弱学习器上做实验对比。优化求解使用 Clarabel，无需 Gurobi 许可。训练好的假设支持 serde 序列化保存，Python 侧提供 fit/predict 接口并兼容 sklearn 估计器。要求 Rust 1.85+，仅保存最终假设、不能从文件续训。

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

- 实现 20 种提升算法（AdaBoost、ERLPBoost、GradientBoosting、BrownBoost 等）并附论文出处
- 统一 Booster/WeakLearner/Classifier trait，booster 可嵌套组合
- 内置决策树、RBF、LogisticRegression、两层网络等弱学习器，支持自定义
- 提供浏览器内 Playground 与 Python 绑定（PyPI 预编译 wheel）

## 适用场景

- 在同一数据与弱学习器上对比不同 boosting 算法的表现
- 在 Rust 项目中训练二分类模型并序列化保存假设
- 用 Python 接口结合 sklearn 自定义弱学习器做提升学习实验

## 场景标签

 · 领域:机器学习/算法实现

## 证据(README 行号)

> L3: MiniBoosts is a Rust library for implementing and comparing boosting algorithms.
> L22: You can also use the algorithms from Python with `pip install miniboosts` (see

## 星数曲线

```mermaid
xychart-beta
    title "rmitsuboshi/miniboosts 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-12", "2026-12-17"]
    y-axis "stars" 55 --> 59
    line [56, 57, 58, 58]
```

2026-11-18 56 → 2026-12-17 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e969bff04842` · [字段定义](../../DATASET.md)*
