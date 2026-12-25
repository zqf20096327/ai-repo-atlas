# JuliaDiff/DifferentiationInterface.jl

⭐ 321 · Julia · MIT · 推送 2026-12-10 · [GitHub](https://github.com/JuliaDiff/DifferentiationInterface.jl) · [官网](https://juliadiff.org/DifferentiationInterface.jl/DifferentiationInterface) · 组织维护

**给 Julia 开发者的自动微分后端统一接口**

为 Julia 中多种自动微分（AD）后端提供统一调用语法的接口包：支持一阶与二阶算子（梯度、Jacobian、Hessian 等）、原地与非原地求导、预备机制（预分配缓存或记录 tape）、内置稀疏性处理，并附带测试与基准工具 DifferentiationInterfaceTest。兼容 ADTypes.jl 定义的 15 个后端；README 提示部分情况下经此接口调用可能比直接调用后端 API 更慢或出错，尤其 Enzyme.jl 未完全支持其活动性与多参数处理。通过 Julia Pkg 安装，有 JMLR 论文可引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一语法调用 15 个 AD 后端（Enzyme、ForwardDiff、Zygote 等）
- 一阶/二阶算子、原地求导、预备机制与稀疏性处理
- 配套 DifferentiationInterfaceTest 提供测试与基准工具
- 提供 JMLR 论文与 Zenodo DOI 引用条目

## 适用场景

- 在 Julia 项目中切换或对比不同自动微分后端
- 对函数求梯度、Jacobian、Hessian 并处理稀疏结构
- 用预备机制预分配缓存以提升重复求导性能

## 场景标签

 · 领域:机器学习基础设施/自动微分

## 证据(README 行号)

> L14: An interface to various automatic differentiation (AD) backends in Julia.
> L18: This package provides a unified syntax to differentiate functions, including:
> L29: We support the following backends defined by ADTypes.jl:

## 星数曲线

```mermaid
xychart-beta
    title "JuliaDiff/DifferentiationInterface.jl 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-25"]
    y-axis "stars" 317 --> 322
    line [318, 319, 320, 321, 321]
```

2026-11-26 318 → 2026-12-25 321（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5eed0568fcf7` · [字段定义](../../DATASET.md)*
