# hanfengzhai/BubbleNet

⭐ 16 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/hanfengzhai/BubbleNet) · [官网](https://doi.org/10.1063/5.0079602) · 个人维护

**面向研究者的微流控气泡动力学 PINN 建模框架**

BubbleNet 是一个用于建模微流控气泡流动的物理信息神经网络（PINN）框架。其架构包含三个组成部分：针对流函数、压力和相场的独立坐标网络；通过自动微分导出的精确无散速度场，并带有可选的两相 Navier-Stokes 和相场 PDE 残差；以及一个时间步长归一化器。该仓库提供了一个可安装的 PyTorch 2 软件包及 CLI，并包含三种运行模式（dnn、semi_pinn、pinn_v2）、随附的单气泡和多气泡 .mat 数据集、单元测试，以及归档的 TensorFlow 1 和 MATLAB 脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种可用模式：dnn、semi_pinn（流函数形式）、pinn_v2（含两相 Navier-Stokes 与相场 PDE 残差）
- 通过流函数自动微分导出精确无散速度场
- 提供可安装的 PyTorch 2 包与命令行入口
- 附带单气泡与多气泡 .mat 数据集及单元测试

## 适用场景

- 训练模型预测微气泡动力学并与 CFD 参考对比
- 复现论文中的物理信息深度学习实验
- 基于 PINN 研究微流控气泡流动建模

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: BubbleNet is a physics-informed neural network framework for modeling microfluidic bubble flow.
> L12: 2. Exact divergence-free velocity fields derived through automatic differentiation: u = ∂ψ/∂y and v = -∂ψ/∂x, with 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5e13154fd420` · [字段定义](../../DATASET.md)*
