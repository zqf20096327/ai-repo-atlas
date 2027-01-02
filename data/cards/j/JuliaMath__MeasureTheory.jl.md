# JuliaMath/MeasureTheory.jl

⭐ 406 · Julia · MIT · 推送 2027-01-01 · [GitHub](https://github.com/JuliaMath/MeasureTheory.jl) · 组织维护

**Julia 概率测度库：组合构建统计模型并求密度、模拟与微分**

以「测度」为统一抽象的 Julia 库：支持用零膨胀、截断、混合、卷积、幂等组合子把小测度拼成统计模型，计算密度与对数密度（含 0/10 等点质量情形）、随机模拟、似然函数构建，并配合 ForwardDiff 做自动微分；还提供共轭先验的 `|` 更新与精确后验预测分布（如 Student's t）。要求 Julia 1.10+，当前 0.20 需从 GitHub main 分支安装，注册版可用 `add MeasureTheory@0.20`。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 组合子构建模型：zero_inflate、censor、missing_at_random、幂运算等
- 密度与对数密度计算同时覆盖连续密度与点质量
- 共轭先验更新与精确后验预测分布（mbind / ▷ 运算符）
- 覆盖 Dirichlet、Pitman-Yor 等贝叶斯非参数过程与马尔可夫链

## 适用场景

- 在 Julia 中构建含截断/零膨胀的概率统计模型
- 为贝叶斯推断计算似然并配合自动微分求梯度
- 使用狄利克雷过程等贝叶斯非参数方法建模

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: Build statistical models in Julia by combining small pieces, then evaluate, simulate, and differentiate them.
> L56: To fit the model, make it a function of its parameters. Together with the data, that gives a likelihood. Install Fo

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f885699dee4d` · [字段定义](../../DATASET.md)*
