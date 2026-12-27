# cmccomb/rust-automl

⭐ 41 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/cmccomb/rust-automl) · [官网](https://crates.io/crates/automl) · 个人维护

**Rust 的自动机器学习库：训练、比较并预测**

基于 SmartCore 估计器的 Rust 自动化机器学习库，支持通过交叉验证比较多个模型、查看得分并用最优模型做预测。覆盖回归、分类、聚类三类任务及多种预处理流程（缩放、插补、编码、PCA 等），通过 settings 配置算法与管线；训练后模型可保存为 JSON 并重新加载用于推理，无需重新拟合。以 Rust crate 形式发布，附 CSV 示例。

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

- 交叉验证比较多个模型并用最优模型预测
- 覆盖回归/分类/聚类算法与可配置预处理管线
- 模型保存为 JSON 后可加载推理，无需重新训练
- CSV 数据加载无需 feature flag

## 适用场景

- 在 Rust 项目中自动化训练和选择回归/分类模型
- 训练后导出模型文件用于纯推理场景
- 对表格数据做 K-means/DBSCAN 等聚类分析

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: Train, compare, and predict with machine-learning models in Rust, using
> L18: Compare classifiers with cross-validation, inspect their scores, and predict with

## 星数曲线

```mermaid
xychart-beta
    title "cmccomb/rust-automl 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-28 41 → 2026-12-27 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9550dd52cffe` · [字段定义](../../DATASET.md)*
