# PushpKharat/DRB

⭐ 83 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/PushpKharat/DRB) · [官网](https://pkboost.vercel.app/) · 个人维护

**面向不平衡表格数据的 Rust 原生梯度提升库**

以 Rust 实现的梯度提升项目，结合直方图分箱与 Shannon 熵引导，面向表格数据。当前受限诊断版仅暴露二分类与显式 MSE 回归，使用单位训练权重与 32 分箱；多分类、自动配置与漂移自适应保留在研究/历史源码中，非受支持接口。Python 侧经 drb-rs 提供 drb_rs 估计器与 scikit-learn 适配器，Rust crate 沿用 pkboost 名称。项目处于受邀 beta 前，发布日期为条件性计划。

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

- Rust 原生梯度提升，直方图分箱 + Shannon 熵引导
- 提供 scikit-learn 适配器（drb_rs.sklearn）
- 针对不平衡数据的二分类与 MSE 回归
- 支持通过 AGENTS.md 规范 AI 辅助贡献的验证流程

## 适用场景

- 在不平衡表格数据上训练二分类模型
- 在 Python 中以 scikit-learn 接口使用 Rust 提升树
- 以显式 MSE 目标做回归建模

## 场景标签

 · 领域:机器学习/表格数据建模

## 证据(README 行号)

> L7: A Rust-native gradient boosting project for tabular data. The restricted diagnostic supports binary classification a
> L15: DRB combines histogram-based gradient boosting with Shannon entropy guidance. The current restricted Python wheels 
> L17: The Python source and diagnostic distribution use `drb-rs`. Import `drb_rs` for native estimators or `drb_rs.sklear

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `899a520b027f` · [字段定义](../../DATASET.md)*
