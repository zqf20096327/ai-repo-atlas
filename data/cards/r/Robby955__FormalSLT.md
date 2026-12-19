# Robby955/FormalSLT

⭐ 35 · Lean · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Robby955/FormalSLT) · [官网](https://robby955.github.io/FormalSLT/) · 个人维护

**给科研人员提供机器可验证的统计学习理论 Lean 4 形式化证明库**

用 Lean 4 逐步机检的机器学习数学证明库：覆盖经验 Bernstein 与 anytime PAC-Bayes 界、VC/Rademacher 理论、度量熵与 chaining、置信序列与 e-process、自适应/平稳轨迹下的风险界，以及 Brier 风险证书 CLI 等示例。通过 Lake 以 git 依赖方式接入 Lean 项目，提供定理地图与声明检索；依赖 Lean 4.32.2 与对应 Mathlib 版本，MIT 许可。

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

- PAC-Bayes、VC、Rademacher、chaining、置信序列等模块化 Lean 形式化结果
- 风险证书 CLI 可检验 held-out 预测的 anytime 期望 Brier 上界并搜索混合权重
- 提供 worked example（8,224 条观测的 Brier 上界 0.073268）与端到端应用
- lake update/cache/build 标准工作流，发布 v0.5.0 打 tag 依赖

## 适用场景

- 在学习理论研究中引用机器可验证的定理证明
- 为泛化界/序贯方法的结果构建可复现的 Lean artifact
- 对预测器或预测混合做 held-out 风险上界证书检验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: FormalSLT is a library of mathematical proofs about machine learning, checked
> L17: from adaptive or dependent trajectories. The goal is a coherent Lean
> L145: FormalSLT currently uses Lean 4.32.2 and Mathlib 4.32.2. The stable topic

## 星数曲线

```mermaid
xychart-beta
    title "Robby955/FormalSLT 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-13", "2026-12-19"]
    y-axis "stars" 31 --> 36
    line [34, 33, 32, 33, 34, 35, 35]
```

2026-11-20 34 → 2026-12-19 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1c083422020d` · [字段定义](../../DATASET.md)*
