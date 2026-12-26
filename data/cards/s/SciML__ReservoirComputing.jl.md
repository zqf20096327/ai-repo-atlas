# SciML/ReservoirComputing.jl

⭐ 234 · Julia · MIT · 推送 2026-12-24 · [GitHub](https://github.com/SciML/ReservoirComputing.jl) · [官网](https://docs.sciml.ai/ReservoirComputing/stable/) · 组织维护

**面向科研用户的储层计算模型 Julia 库：构建与训练 ESN 等模型**

提供 Echo State Networks、liquid state machines、conceptors、NGRC 等储层计算模型实现的 Julia 库，面向科学机器学习场景。提供基础层、低层构建块（ESNCell、LinearReadout、SVMReadout 等）、10 余种 ESN 变体与完整模型，含 20+ 储层初始化器和多种训练算法（岭回归默认 QRFactorization，另支持 LIBSVM、MLJLinearModels 路径）。通过 Julia Pkg 安装，稀疏矩阵计算依赖 SparseArrays.jl，README 附 Lorenz 系统训练示例与论文引用信息。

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

- 提供 10 余种 ESN 变体及 LSM、Conceptor、NGRC、RECA 等模型
- 20+ 储层初始化器与 5+ 输入层初始化器
- 多种训练算法：岭回归（QRFactorization 默认）、LIBSVM、MLJLinearModels
- 通过 SparseArrays.jl 进行稀疏矩阵计算

## 适用场景

- 训练 ESN 学习动力系统（如 Lorenz 系统）的时间序列行为
- 在科学机器学习流程中构建储层计算模型
- 研究并对比不同储层计算变体的行为

## 场景标签

 · 领域:科研/机器学习库

## 证据(README 行号)

> L14: ReservoirComputing.jl provides an efficient, modular and easy to use
> L25: ReservoirComputing.jl provides layers, models, and functions to help build and train

## 星数曲线

```mermaid
xychart-beta
    title "SciML/ReservoirComputing.jl 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 233 --> 235
    line [234, 234]
```

2026-11-27 234 → 2026-12-26 234（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `869f2b782a5f` · [字段定义](../../DATASET.md)*
