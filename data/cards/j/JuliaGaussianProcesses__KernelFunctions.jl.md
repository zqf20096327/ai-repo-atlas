# JuliaGaussianProcesses/KernelFunctions.jl

⭐ 277 · Julia · MIT · 推送 2027-01-01 · [GitHub](https://github.com/JuliaGaussianProcesses/KernelFunctions.jl) · [官网](https://juliagaussianprocesses.github.io/KernelFunctions.jl/stable/) · 组织维护

**Julia 机器学习核函数通用库：构建与操作核函数**

面向 Julia 生态的通用核函数（kernel）包，提供创建与操作核函数的灵活框架及大量现成实现。设计目标包括灵活的核间运算 API、与模型无关的即插即用结构（可与 ParameterHandling.jl、Functors.jl 等参数处理包互操作），以及与 ForwardDiff.jl、Zygote.jl 等自动微分包的兼容性。README 给出示例代码；该包取代已停止维护的 MLKernels.jl，被 AbstractGPs.jl、Stheno.jl 等下游包使用。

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

- 提供创建与操作核函数的灵活框架及大量实现
- 模型无关、即插即用，可与参数处理包互操作
- 核函数支持 ForwardDiff.jl、Zygote.jl 等自动微分

## 适用场景

- 为高斯过程模型提供核函数实现
- 在机器学习管道中组合与变换核函数
- 需要自动微分支持的可微核计算

## 场景标签

 · 领域:机器学习/科学计算

## 证据(README 行号)

> L12: ## Kernel functions for machine learning
> L15: It provides a flexible framework for creating kernel functions and manipulating them, and an extensive collection o

## 星数曲线

```mermaid
xychart-beta
    title "JuliaGaussianProcesses/KernelFunctions.jl 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 276 --> 278
    line [277, 277]
```

2026-12-03 277 → 2027-01-02 277（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `63fa3e30a68b` · [字段定义](../../DATASET.md)*
