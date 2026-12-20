# nedtaylor/athena

⭐ 41 · Fortran · MIT · 推送 2026-12-16 · [GitHub](https://github.com/nedtaylor/athena) · 个人维护

**给 Fortran 科学计算用户提供神经网络训练部署库**

ATHENA 是一个用于开发、训练和部署神经网络的 Fortran 库。核心能力包括通过抽象接口扩展层/激活/优化器/损失函数、图神经网络与物理信息神经网络等科学 ML 架构、原生图数据支持与内置自动微分。面向材料科学、等离子体物理、计算流体力学等需要与大型 Fortran 模拟代码集成的场景。构建依赖 Fortran 2018 编译器、fpm/CMake/Spack 及 coreutils/graphstruc/diffstruc 库，支持 OpenMP 线程化构建与可选 wandb 集成。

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

- 通过抽象接口实现扩展，无需修改核心代码
- 支持图神经网络、PINN、神经算子与逆设计架构
- 内置自动微分与图数据原生支持
- 纯 Fortran 端到端工作流，支持 OpenMP 并行

## 适用场景

- 在大型 Fortran 模拟代码中嵌入神经网络训练与推理
- 基于 PINN 求解物理问题
- 图结构数据的消息传递神经网络建模
- MNIST 等基准上的网络训练实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L11: ATHENA (Adaptive Training for High Efficiency Neural network Applications) is a Fortran library for developing, tra
> L22: - __Scientific ML architectures__ — graph neural networks, physics-informed neural networks, neural operators, and 
> L24: - __End-to-end workflows in Fortran__ — no cross-language integration layers, suited to large-scale codes in materi

## 星数曲线

```mermaid
xychart-beta
    title "nedtaylor/athena 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-17", "2026-12-20"]
    y-axis "stars" 37 --> 42
    line [38, 39, 41, 41]
```

2026-11-21 38 → 2026-12-20 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8ffa93f40d75` · [字段定义](../../DATASET.md)*
