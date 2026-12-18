# astroautomata/SymbolicRegression.jl

⭐ 823 · Julia · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/astroautomata/SymbolicRegression.jl) · [官网](https://julia.pysr.ai) · 组织维护

**Julia 符号回归库：从数据搜索优化目标的符号表达式**

以 Julia 实现的符号回归库，通过进化搜索寻找优化给定目标的符号表达式，输出 Pareto 前沿上的表达式（按精度与复杂度权衡）。提供 SRRegressor/MultitargetSRRegressor 高层接口（兼容 MLJ 的 machine/fit!/predict 工作流）与底层 equation_search 函数；表达式以 Expression/Node 类型表示，可转换到 SymbolicUtils.jl 并直接对数据求值。安装通过 Julia 的 Pkg.add 完成，README 未给出桌面安装包或 Docker 途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 高层回归接口与底层 equation_search 函数两种用法
- 输出按精度-复杂度组织的 Pareto 前沿表达式
- 与 MLJ 生态兼容（pipelines、tuning 等）
- 表达式可导出到 SymbolicUtils.jl 并可对数据求值

## 适用场景

- 从数据中搜索解析形式的函数关系
- 在 MLJ 工作流中做可解释的回归建模
- 将发现的公式导出为符号表达式做化简与后续分析

## 场景标签

 · 领域:机器学习/科学计算

## 证据(README 行号)

> L1: SymbolicRegression.jl searches for symbolic expressions which optimize a particular objective.
> L71: Finally, we can make predictions with the expressions
> L91: For fitting multiple outputs, one can use `MultitargetSRRegressor`

## 星数曲线

```mermaid
xychart-beta
    title "astroautomata/SymbolicRegression.jl 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-18"]
    y-axis "stars" 816 --> 824
    line [817, 819, 820, 821, 823, 823]
```

2026-11-19 817 → 2026-12-18 823（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7c280dc013b6` · [字段定义](../../DATASET.md)*
