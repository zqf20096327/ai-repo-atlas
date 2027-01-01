# PushpKharat/DRB

⭐ 83 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PushpKharat/DRB) · [官网](https://pkboost.vercel.app/) · 个人维护

**面向不平衡数据的 Rust 原生梯度提升库**

DRB（原名 PKBoost）是一个 Rust 原生的梯度提升项目，支持二分类、one-vs-rest 多分类与回归，基于直方图提升并结合 Shannon 熵引导与类别不平衡处理（类权重、中位数插补），以 Rayon 实现并行训练路径；实验性组件提供分布漂移的监测与自适应重训练，作者声明仍在验证中。提供 Python 包（PyPI，带 sklearn 接口）与 Rust crate，现有包名仍沿用 pkboost。README 标注 2027 年 1 月计划以 drb-rs 包名开展受邀 beta，稳定版尚待正确性与兼容性检查。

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

- 直方图梯度提升 + Shannon 熵引导 + 类别不平衡工具（类权重、ROC-AUC/PR-AUC 指标）
- 实验性漂移监测与自适应重训练组件
- Rayon 并行训练路径；提供 Python（sklearn 兼容接口）与 Rust crate 两种形态
- 缺失数值的中位数插补

## 适用场景

- 欺诈检测等类别不平衡场景的分类建模
- 数据分布可能随时间变化的分类/回归任务
- 在 Python 中用 sklearn 风格接口训练梯度提升模型

## 场景标签

 · 领域:机器学习/结构化数据建模

## 证据(README 行号)

> L7: A Rust-native gradient boosting project for imbalanced data and changing distributions.
> L18: DRB combines histogram-based gradient boosting with Shannon entropy guidance, class-imbalance tools, and experiment

## 星数曲线

```mermaid
xychart-beta
    title "PushpKharat/DRB 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 82 --> 84
    line [83, 83]
```

2026-12-31 83 → 2027-01-01 83（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b91ad142f0bf` · [字段定义](../../DATASET.md)*
