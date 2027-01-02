# cmccomb/rust-automl

⭐ 41 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/cmccomb/rust-automl) · [官网](https://crates.io/crates/automl) · 个人维护

**Rust 开发者的自动化机器学习训练与比较库**

基于 SmartCore 估计器的 Rust 自动化机器学习库：通过交叉验证训练并比较多个回归、分类、聚类模型，生成评分排行并自动选用最优模型预测。内置缩放、插补、类别编码、PCA/SVD、多项式特征等预处理管线，拟合后的预处理可在推理时复用。支持 CSV 数据输入、模型 save/load 持久化，以及分层折、分组/时序/留出集等监督验证方式。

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

- 交叉验证训练并比较多个模型，输出评分排行与最优预测
- 回归/分类/聚类多算法候选与可配置预处理管线
- CSV 加载无需 feature flag，模型可 JSON 持久化
- 支持分层折、分组、时序与留出集验证划分

## 适用场景

- 在 Rust 项目里自动比较多种回归/分类模型并预测
- 为表格数据搭建带预处理的训练-推理管线
- 训练后将模型保存为 JSON 供后续加载使用

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: Train, compare, and predict with machine-learning models in Rust, using
> L20: Compare classifiers with cross-validation, inspect their scores, and predict with

## 星数曲线

```mermaid
xychart-beta
    title "cmccomb/rust-automl 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-03 41 → 2027-01-02 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `096b9e0b8b7b` · [字段定义](../../DATASET.md)*
