# PushpKharat/DRB

⭐ 83 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/PushpKharat/DRB) · [官网](https://pkboost.vercel.app/) · 个人维护

**面向不平衡表格数据的 Rust 梯度提升库**

Rust 原生的表格数据梯度提升库，结合直方图提升、Shannon 熵引导与类别不平衡处理工具，并提供实验性的数据漂移检测与响应组件；支持二分类、one-vs-rest 多分类与回归。Python 分发名为 drb-rs，提供 scikit-learn 适配器；Rust crate 沿用 pkboost 以保持下游兼容。项目处于受限诊断构建阶段，多分类、自动配置与自适应训练不在当前支持范围内，正式发布日期尚待验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 直方图梯度提升结合 Shannon 熵引导
- 内置类别不平衡处理工具
- 实验性数据漂移检测与响应组件
- 提供 scikit-learn 适配器（drb_rs.sklearn）

## 适用场景

- 在 Python 中用 scikit-learn 接口训练不平衡表格数据的分类模型
- 在需要漂移监测的场景中试验检测数据分布变化
- 通过 Rust crate pkboost 在 Rust 项目中调用模型训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: A Rust-native gradient boosting library for tabular data, with classification, regression, and experimental drift mo
> L15: DRB combines histogram-based gradient boosting with Shannon entropy guidance, class-imbalance tools, and experiment
> L17: The intended Python distribution is `drb-rs`. Import `drb_rs` for native estimators or `drb_rs.sklearn` for scikit-

## 星数曲线

```mermaid
xychart-beta
    title "PushpKharat/DRB 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 82 --> 84
    line [83, 83]
```

2026-12-31 83 → 2027-01-02 83（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `65d9a02f0224` · [字段定义](../../DATASET.md)*
