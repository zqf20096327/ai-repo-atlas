# ReactiveBayes/RxInfer.jl

⭐ 428 · Jupyter Notebook · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ReactiveBayes/RxInfer.jl) · [官网](https://rxinfer.com/) · 组织维护

**科研用 Julia 贝叶斯推断库：因子图上自动消息传递**

面向概率模型开发者的 Julia 推断包：用户用 GraphPPL 的 @model 宏书写模型描述，包将其转换为因子图，并依据模型结构自动生成消息传递算法，支持共轭先验-似然对的解析后验，也支持 LocalLaplace、ExpectationPropagation 等无精确规则时的近似方案。通过 Julia 包管理器安装，依赖 ReactiveMP、GraphPPL、ExponentialFamily、Rocket 四个核心包，附带 RxInferExamples.jl 示例仓库与匿名遥测（可关闭）。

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

- 给定概率模型自动生成因子图消息传递推断算法
- @model 宏以接近数学公式的语法定义模型
- 共轭配对使用解析后验，支持 LocalLaplace/ExpectationPropagation 等近似 fallback
- 由 ReactiveMP/GraphPPL/ExponentialFamily/Rocket 四个核心包组成

## 适用场景

- 估计硬币偏差等贝叶斯参数推断
- 线性高斯状态空间模型的隐状态估计
- logistic 回归等无精确消息规则模型的近似推断
- 销售预测、隐马尔可夫模型等时序建模

## 场景标签

 · 领域:科研计算/概率机器学习

## 证据(README 行号)

> L17: `RxInfer.jl` is a Julia package for automatic Bayesian inference on a factor graph with reactive message passing.
> L19: Given a probabilistic model, RxInfer allows for efficient message-passing-based Bayesian inference. It uses the mod
> L143: Once we have defined our model, the next step is to use the `RxInfer` API to infer quantities of interest. To do t

## 星数曲线

```mermaid
xychart-beta
    title "ReactiveBayes/RxInfer.jl 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-18"]
    y-axis "stars" 423 --> 429
    line [424, 425, 426, 428, 428]
```

2026-11-19 424 → 2026-12-18 428（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f282bfeb39c3` · [字段定义](../../DATASET.md)*
