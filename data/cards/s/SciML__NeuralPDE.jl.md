# SciML/NeuralPDE.jl

⭐ 1,244 · Julia · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/SciML/NeuralPDE.jl) · [官网](https://docs.sciml.ai/NeuralPDE/stable/) · 组织维护

**科研计算开发者用 PINN 神经网络求解微分方程的 Julia 库**

NeuralPDE.jl 是 SciML 生态下的 Julia 求解器包，用物理信息神经网络（PINN）求解偏微分方程，并借助神经随机微分方程以比经典方法更广的通用性求解 PDE。支持 ODE/SDE/RODE/PDE 求解、自定义损失混合数据拟合、从符号接口自动构造物理信息损失函数，离散化到 ModelingToolkit 系统并生成优化问题，兼容 Flux.jl 与 Lux.jl 的 GPU 层及 NeuralOperators.jl。安装方式为 Julia 标准包管理器 `] add NeuralPDE`。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 ODE、SDE、RODE、PDE 的物理信息神经网络求解
- 从高层符号接口自动构造物理信息损失函数
- 兼容 Flux.jl 与 Lux.jl 的 GPU 机器学习层
- 兼容 NeuralOperators.jl 混合 DeepONet 与傅里叶神经算子

## 适用场景

- 用 PINN 求解二维泊松方程等偏微分方程
- 把微分方程求解与数据拟合混合建模
- 在 Julia 科学机器学习工作流中接入 GPU 训练

## 场景标签

 · 领域:科学计算/科学机器学习

## 证据(README 行号)

> L12: NeuralPDE.jl is a solver package which consists of neural network solvers for
> L31:  - Physics-Informed Neural Networks for ODE, SDE, RODE, and PDE solving

## 星数曲线

```mermaid
xychart-beta
    title "SciML/NeuralPDE.jl 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-24"]
    y-axis "stars" 1239 --> 1245
    line [1241, 1240, 1241, 1242, 1243, 1244, 1243, 1243]
```

2026-11-25 1,241 → 2026-12-24 1,243（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ed3185365036` · [字段定义](../../DATASET.md)*
