# cmccomb/rust-automl

⭐ 41 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/cmccomb/rust-automl) · [官网](https://crates.io/crates/automl) · 个人维护

**Rust 开发者：一行设置完成多模型训练对比与预测**

基于 SmartCore 估计器的 Rust 自动化机器学习库：用户通过可配置的 settings 选择算法与预处理流程，train() 带交叉验证对比多个模型，输出得分并可用最优模型做预测。支持回归、分类、聚类三类任务及缩放、缺失填补、编码、PCA 等预处理；拟合后的预处理复用于推理；模型可保存为 JSON 并在相同类型间加载。以 crates.io 包发布，示例支持 CSV 输入。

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

- 交叉验证对比多模型，用最优模型预测
- 回归/分类/聚类任务与可配置预处理流水线
- 模型保存/加载为 JSON，含拟合后的预处理
- 内置 load_csv_features / load_labeled_csv 的 CSV 输入

## 适用场景

- 在 Rust 项目里快速跑通分类或回归基线模型
- 批量对比多种算法选型并保留最优模型
- 训练后保存模型文件供后续加载推理

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7: Train, compare, and predict with machine-learning models in Rust, using
> L34: - **Regression:** linear, ridge, lasso, elastic net, decision trees, random forests,

## 星数曲线

```mermaid
xychart-beta
    title "cmccomb/rust-automl 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-29 41 → 2026-12-28 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `15d25712dbdf` · [字段定义](../../DATASET.md)*
