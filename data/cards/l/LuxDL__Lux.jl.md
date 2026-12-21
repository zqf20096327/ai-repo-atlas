# LuxDL/Lux.jl

⭐ 747 · Julia · MIT · 推送 2026-12-20 · [GitHub](https://github.com/LuxDL/Lux.jl) · [官网](https://lux.csail.mit.edu/) · 组织维护

**Julia 深度学习库：构建与训练神经网络，经 XLA 编译运行**

Lux 是 Julia 语言下的深度学习库，提供显式参数化的神经网络构建方式，支持通过 Reactant/Enzyme 将模型编译到 XLA 后端（覆盖 GPU/TPU），也支持原生 Julia 配合 Zygote 做自动微分的路径。安装依赖的包包括 LuxLib、LuxCore、MLDataDevices、WeightInitializers 等子包，GPU 支持需按平台额外安装 LuxCUDA、AMDGPU、Metal 或 oneAPI。提供示例目录与分类文档教程，可通过 Pkg 安装，并给出完整测试套件的分组运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 显式参数化神经网络构建（配套论文引用条目）
- Reactant & Enzyme 路径编译到 XLA 后端运行
- 原生 Julia + Zygote 的替代路径，GPU 支持按平台选装 LuxCUDA/AMDGPU/Metal/oneAPI
- 文档内置按类别组织的教程与自包含示例

## 适用场景

- 在 Julia 中搭建并训练神经网络模型
- 需要将模型编译到 XLA 在 GPU/TPU 上运行
- 科学机器学习场景下的深度学习实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L17:  Elegant & Performant Deep Learning in JuliaLang
> L56: ```julia
> L67: # using LuxCUDA, AMDGPU, Metal, oneAPI # Optional packages for GPU support

## 星数曲线

```mermaid
xychart-beta
    title "LuxDL/Lux.jl 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-11-30", "2026-12-10", "2026-12-13", "2026-12-21"]
    y-axis "stars" 740 --> 748
    line [741, 742, 743, 744, 745, 747, 747]
```

2026-11-22 741 → 2026-12-21 747（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7caaed4525ff` · [字段定义](../../DATASET.md)*
