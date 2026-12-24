# SciML/HighDimPDE.jl

⭐ 90 · Julia · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/SciML/HighDimPDE.jl) · [官网](https://docs.sciml.ai/HighDimPDE/stable/) · 组织维护

**用深度学习方法求解高维非线性 PDE 的 Julia 包**

HighDimPDE.jl 是一个 Julia 包，用于求解高维非局部、非线性偏微分方程（PDE），采用 Deep BSDE（深度倒向随机微分方程）与 Feynman-Kac 方法，声称避免维数灾难问题。求解对象为形如含积分项、梯度项与 Hessian 项的半线性方程，支持初值与边界条件、维数 d 较大的情形。通过 Julia 的 Pkg 包管理器安装，提供稳定版与开发版在线文档，起步示例见文档与 test 目录，并附 2022 年 arXiv 参考论文。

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

- 基于 Deep BSDE 与 Feynman-Kac 方法的高维 PDE 求解
- 支持非局部、非线性 PDE 及初值/边界条件
- 通过 Julia Pkg 一行命令安装
- 提供稳定版与开发版在线文档及参考论文

## 适用场景

- 求解维数较高的非线性 PDE 数值解
- 基于深度学习逼近方法做微分方程数值实验
- 配合 SciML 生态做科学机器学习研究

## 场景标签

 · 领域:科学计算/科学机器学习

## 证据(README 行号)

> L12: **HighDimPDE.jl** is a Julia package to **solve Highly Dimensional non-local, non-linear PDEs** of the form
> L47:  - Boussange, V., Becker, S., Jentzen, A., Kuckuck, B., Pellissier, L., Deep learning approximations for non-local 

## 星数曲线

```mermaid
xychart-beta
    title "SciML/HighDimPDE.jl 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-18", "2026-12-24"]
    y-axis "stars" 87 --> 91
    line [88, 89, 90, 90]
```

2026-11-25 88 → 2026-12-24 90（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bafb84761f52` · [字段定义](../../DATASET.md)*
