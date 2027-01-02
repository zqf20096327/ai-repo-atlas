# Robby955/FormalSLT

⭐ 39 · Lean · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Robby955/FormalSLT) · [官网](https://robby955.github.io/FormalSLT/) · 个人维护

**统计学习理论的 Lean 4 机器校验证明库**

FormalSLT 是一个用 Lean 4 逐条机器校验的机器学习数学证明库，覆盖 VC/Rademacher 理论、度量熵与 chaining、PAC-Bayes 界、置信序列与 e-process、自适应/依赖轨迹学习与平稳风险等结果，目标是为经典学习理论与序贯方法提供可组合、可扩展的形式化基础。附带 Python 验证器与风险证书 CLI，可对持有的预测数据检查 Brier 风险的 anytime 上界，并通过 lake 构建。要求 Lean 4.32.2 与 Mathlib 4.32.2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 VC、Rademacher、PAC-Bayes、置信序列等学习理论结果的形式化证明
- 提供 Python 验证器与 risk certificate CLI，可对预测数据检查 certified 上界
- 通过 Lake 项目依赖引入，提供四个稳定 topic import
- 所有证明由 Lean 4 逐步机器校验

## 适用场景

- 在 Lean/Mathlib 项目中引用学习理论的形式化定理
- 对模型误差界声明进行机器校验复核
- 复现论文附带的形式化 artifact

## 场景标签

 · 领域:形式化数学/机器学习理论

## 证据(README 行号)

> L10: FormalSLT is a library of mathematical proofs about machine learning, checked
> L17: from adaptive or dependent trajectories. The goal is a coherent Lean
> L205: - `FormalSLT/PACBayes`: PAC-Bayes inequalities and change-of-measure tools

## 星数曲线

```mermaid
xychart-beta
    title "Robby955/FormalSLT 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 33 --> 40
    line [34, 35, 36, 39, 39]
```

2026-12-03 34 → 2027-01-02 39（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `66210001b93e` · [字段定义](../../DATASET.md)*
