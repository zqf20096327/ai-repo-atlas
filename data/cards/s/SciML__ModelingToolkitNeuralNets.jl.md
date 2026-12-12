# SciML/ModelingToolkitNeuralNets.jl

⭐ 43 · Julia · MIT · 推送 2026-12-10 · [GitHub](https://github.com/SciML/ModelingToolkitNeuralNets.jl) · [官网](https://docs.sciml.ai/ModelingToolkitNeuralNets/stable/) · 组织维护

**面向科研的 Julia 库：在符号建模系统中嵌入神经网络求解 UDE**

ModelingToolkitNeuralNets.jl 是一个 Julia 包，用于创建类似 MTKStandardLibrary 组件形式的神经网络模块，并将其用于求解 Universal Differential Equations。通过 RealInputArray 与 RealOutputArray 组件，神经网络可接入 ODESystem 方程的任意部分，为模型中缺失的物理部分补充学习项。README 记录了 v2/v3 的破坏性变更：v3 中 NeuralNetworkBlock 以单一可调用参数 lux_apply 存储 Lux 模型，v2 将端口简化为普通向量变量并移除对 ModelingToolkitStandardLibrary 的依赖。提供 stable 与 in-development 文档。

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

- 提供 NeuralNetworkBlock 组件，可嵌入 ODESystem 方程任意部分
- 通过 RealInputArray/RealOutputArray 端口与物理模型连接
- 基于 Lux 模型，支持求解后评估网络（sol.pssys.nn.lux_apply）
- 提供 stable 与 in-development 两版文档

## 适用场景

- 构建通用微分方程（UDE）混合物理与神经网络模型
- 为已知动力学模型中缺失的物理项补充神经网络
- 在 ModelingToolkit 符号建模工作流中使用神经网络组件

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: ModelingToolkitNeuralNets.jl is a package to create neural network blocks defined similar to MTKStandardLibrary com
> L12: ## Tutorials and Documentation

## 星数曲线

```mermaid
xychart-beta
    title "SciML/ModelingToolkitNeuralNets.jl 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-12-12"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-13 41 → 2026-12-12 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `54a4fbda1532` · [字段定义](../../DATASET.md)*
