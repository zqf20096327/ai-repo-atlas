# ReactiveBayes/RxInfer.jl

⭐ 428 · Jupyter Notebook · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ReactiveBayes/RxInfer.jl) · [官网](https://rxinfer.com/) · 组织维护

**Julia 贝叶斯推断库：从概率模型自动生成消息传递推断算法**

面向 Julia 用户的贝叶斯推断包：用户以 GraphPPL 的 @model 宏描述概率模型，RxInfer 在因子图上通过反应式消息传递自动执行推断，支持静态数据与流式场景；对共轭似然-先验组合利用解析后验，无精确规则时提供 LocalLaplace、ExpectationPropagation 等 fallback 近似方案。通过 Julia 包管理器安装，由 ReactiveMP、GraphPPL、ExponentialFamily、Rocket 四个核心包组成，隶属 NumFocus 支持的开源科学计算生态。默认收集匿名遥测，可选择性关闭。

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

- 基于因子图消息传递的自动贝叶斯推断，支持静态与流式数据
- @model 宏以接近数学公式的语法指定概率模型
- 无精确消息规则时提供 LaplacePropagation、ExpectationPropagation 等近似方案
- 由 ReactiveMP/GraphPPL/ExponentialFamily/Rocket 四个核心包构成

## 适用场景

- 状态空间模型的潜变量估计
- 估计硬币偏置等参数推断任务
- 含无精确规则节点的逻辑回归类模型推断
- 时变自回归模型的时间序列预测

## 场景标签

 · 领域:机器学习/概率编程

## 证据(README 行号)

> L17: `RxInfer.jl` is a Julia package for automatic Bayesian inference on a factor graph with reactive message passing.
> L19: Given a probabilistic model, RxInfer allows for efficient message-passing-based Bayesian inference. It uses the mod
> L47: - RxInfer: A Julia package for reactive real-time Bayesian inference - a reference paper for the `RxInfer.jl` frame

## 星数曲线

```mermaid
xychart-beta
    title "ReactiveBayes/RxInfer.jl 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-18", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-06"]
    y-axis "stars" 418 --> 429
    line [419, 422, 423, 424, 425, 426, 428, 428]
```

2026-11-06 419 → 2026-12-06 428（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bb2782e799a1` · [字段定义](../../DATASET.md)*
