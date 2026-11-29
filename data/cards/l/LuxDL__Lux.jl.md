# LuxDL/Lux.jl

⭐ 743 · Julia · MIT · 推送 2026-11-28 · [GitHub](https://github.com/LuxDL/Lux.jl) · [官网](https://lux.csail.mit.edu/) · 组织维护

**Julia 深度学习库：显式参数化神经网络，XLA 加速**

基于 Julia 的深度学习框架，以显式参数化方式构建神经网络，通过 Reactant.jl 编译到 XLA 后端以获得性能。核心功能拆分为 LuxLib、LuxCore、MLDataDevices、WeightInitializers 等子包；GPU 支持通过 LuxCUDA、AMDGPU、Metal、oneAPI 等可选包提供。通过 Julia Pkg 安装，Google Colab 预装 Lux 与 Reactant。README 提供基准测试链接、示例目录、引用条目与贡献/测试/文档构建说明。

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

- 显式参数化的深度神经网络构建（Julia 语言）
- Reactant/Enzyme 后端编译到 XLA，另支持原生 Julia + Zygote 路径
- GPU 支持通过 LuxCUDA/AMDGPU/Metal/oneAPI 可选包
- 模块化子包结构（LuxLib/LuxCore/MLDataDevices 等）

## 适用场景

- 在 Julia 中构建和训练神经网络
- 科学机器学习中的可微分模型开发
- 利用 XLA 编译加速 Julia 深度学习训练
- 在 GPU（NVIDIA/AMD/Apple/Intel）上运行模型

## 场景标签

 · 领域:机器学习/深度学习框架

## 证据(README 行号)

> L17:  Elegant & Performant Deep Learning in JuliaLang
> L18:  Model with the elegance of Julia, and the performance of XLA.

## 星数曲线

```mermaid
xychart-beta
    title "LuxDL/Lux.jl 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-27", "2026-11-29"]
    y-axis "stars" 736 --> 744
    line [737, 738, 737, 738, 740, 741, 742, 743, 743]
```

2026-10-27 737 → 2026-11-29 743（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1ed7ab53fb3e` · [字段定义](../../DATASET.md)*
