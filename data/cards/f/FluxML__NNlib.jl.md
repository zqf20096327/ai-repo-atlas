# FluxML/NNlib.jl

⭐ 258 · Julia · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/FluxML/NNlib.jl) · 组织维护

**Julia 神经网络基础函数库，为 Flux 等提供原语**

NNlib.jl 是一个 Julia 语言包，提供面向神经网络的基础函数库，包括 softmax、sigmoid、批乘法、卷积和池化等，可被 Flux.jl 加载使用，也可独立使用。为配合自动微分，包内为各函数定义了梯度：一级支持 Zygote.jl 与 Enzyme.jl（有梯度测试覆盖），二级实验性支持 Mooncake.jl。GPU 支持通过包扩展提供，需引入 CUDA/cuDNN、AMDGPU 或 Metal 等后端包加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 softmax、sigmoid、批乘法、卷积、池化等神经网络原语函数
- 为函数定义梯度，一级支持 Zygote.jl 与 Enzyme.jl，实验性支持 Mooncake.jl
- GPU 支持以包扩展形式提供，覆盖 CUDA/cuDNN、AMDGPU、Metal 后端
- 可独立于 Flux.jl 使用

## 适用场景

- 为 Julia 深度学习代码提供卷积、池化等基础算子
- 在 Flux.jl 之外独立使用神经网络原语函数
- 配合 Zygote/Enzyme 等自动微分包进行可微计算

## 场景标签

 · 领域:机器学习/深度学习库

## 证据(README 行号)

> L7: This package provides a library of functions useful for neural networks, such as softmax, sigmoid, batched multiplic
> L9: For use with automatic differentiation (AD), this package defines gradients for its functions. AD packages are suppo

## 星数曲线

```mermaid
xychart-beta
    title "FluxML/NNlib.jl 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-17", "2026-12-26"]
    y-axis "stars" 257 --> 260
    line [258, 259, 258, 258]
```

2026-11-27 258 → 2026-12-26 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `14b918bc623c` · [字段定义](../../DATASET.md)*
