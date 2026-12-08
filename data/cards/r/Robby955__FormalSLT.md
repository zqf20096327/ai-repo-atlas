# Robby955/FormalSLT

⭐ 34 · Lean · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Robby955/FormalSLT) · [官网](https://robby955.github.io/FormalSLT/) · 个人维护

**面向科研的统计学习理论 Lean 4 机器校验证明库**

用 Lean 4 逐步机器校验的机器学习数学证明库，覆盖模型误差可信度的多种情形：新数据、多模型择优后、多次重复检验时。内容包括 VC 与 Rademacher 理论、度量熵与 chaining、PAC-Bayes 界、置信序列与 e-processes、自适应/相依轨迹下的学习，以及平稳与马尔可夫风险等。通过 Lake 作为依赖安装，提供定理地图与可搜索声明，附排队控制等端到端应用示例。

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

- Sauer-Shelah、VC 一致偏差与 ERM 超额风险界
- anytime PAC-Bayes 与经验 Bernstein 界（单一事件覆盖所有样本量）
- 置信序列、e-processes 与财富加权下注策略主定理
- 24 状态受控排队等端到端 worked example

## 适用场景

- 在 Lean 形式化项目中引入统计学习理论结果
- 为学习理论证明提供可复用的 Lean 基础库
- 查找置信序列或 PAC-Bayes 相关定理的机器校验版本

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: FormalSLT is a library of mathematical proofs about machine learning, checked
> L17: from adaptive or dependent trajectories. The goal is a coherent Lean
> L139: FormalSLT currently uses Lean 4.32.2 and Mathlib 4.32.2. The stable topic

## 星数曲线

```mermaid
xychart-beta
    title "Robby955/FormalSLT 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-08"]
    y-axis "stars" 31 --> 39
    line [38, 35, 34, 33, 32, 33, 34, 34]
```

2026-11-08 38 → 2026-12-08 34（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `81c8b32bfff7` · [字段定义](../../DATASET.md)*
