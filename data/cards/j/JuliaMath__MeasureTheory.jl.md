# JuliaMath/MeasureTheory.jl

⭐ 406 · Julia · MIT · 推送 2026-12-31 · [GitHub](https://github.com/JuliaMath/MeasureTheory.jl) · 组织维护

**Julia 测度论建模库：组合概率组件并求密度/模拟/微分**

以测度（measure）为基本单元的 Julia 统计建模库：将 zero_inflate、censor、missing_at_random 等小组件组合成模型，支持计算 logdensity、随机模拟、似然构造，并配合 ForwardDiff 求导；共轭先验下用 `|` 求精确后验、`▷` 求预测分布。覆盖多种参数化的分布、乘积/混合/截断等组合方式、马尔可夫链等随机过程，以及 Dirichlet 与 Pitman-Yor 等贝叶斯非参数过程。需要 Julia 1.10+，梯度示例依赖可选包 ForwardDiff。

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

- 以测度为统一抽象，覆盖非正规密度、非正常先验与混合连续/点质量情形
- 组件化组合分布：零膨胀、截断、随机缺失、乘积、混合、卷积
- 共轭先验下 `|` 给出精确后验、`▷` 给出预测分布
- 支持 logdensity 计算、模拟与基于 ForwardDiff 的自动微分

## 适用场景

- 在 Julia 中组合小组件构建统计模型并计算似然
- 表达单一边正规化密度无法描述的模型（非正常先验、点质量混合）
- 用共轭结构求精确后验与预测分布
- 配合自动微分库做基于梯度的参数拟合

## 场景标签

 · 领域:概率统计/科学计算

## 证据(README 行号)

> L9: Build statistical models in Julia by combining small pieces, then evaluate, simulate, and differentiate them.
> L83: - Bayesian nonparametrics, such as Dirichlet and Pitman-Yor processes
> L88: Real models are full of things that a single normalized density can't describe: improper priors, unnormalized poste

## 星数曲线

```mermaid
xychart-beta
    title "JuliaMath/MeasureTheory.jl 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 404 --> 407
    line [405, 406, 406]
```

2026-12-31 405 → 2027-01-02 406（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5e14646085b4` · [字段定义](../../DATASET.md)*
