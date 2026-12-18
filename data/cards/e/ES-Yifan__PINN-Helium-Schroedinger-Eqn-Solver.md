# ES-Yifan/PINN-Helium-Schroedinger-Eqn-Solver

⭐ 4 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ES-Yifan/PINN-Helium-Schroedinger-Eqn-Solver) · 个人维护

**求解类氦原子薛定谔方程波函数的 PINN 代码**

基于 PyTorch 的物理信息神经网络（PINN），通过训练波函数模型求解类氦原子/离子的薛定谔方程。支持不同原子序数 Z、主量子数 n、角动量 L 与自旋多重态（单态/三重态）的 1snL 态，仅支持 Lz=0 情形。采用带衰减因子的（反）对称 ansatz，提供多种损失函数（含变分法），训练后生成 Metropolis-Hastings 电子云样本用于能量蒙特卡洛估计与可视化。通过 Config 实例配置实验条件，main.py 中的 quick_start() 可直接运行。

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

- 支持不同 Z/n/L/自旋多重态的 1snL 态求解
- 多种损失函数可选，含基于变分法的 rayleigh/dirichlet/hybrid 损失
- 正交损失处理简并态的高激发态
- 训练后生成 Metropolis-Hastings 电子云样本用于能量估计与可视化

## 适用场景

- 计算类氦原子/离子不同状态的能量本征值
- 学习 PINN 求解量子力学问题的实现方式
- 可视化不同态的电子云分布

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: This is a Physics-Informed Neural Network (PINN) based on PyTorch that trains wavefunction models to solve Schröding
> L3: It works on various states $1snL$ with different atomic numbers ($Z$, `Config.Z`), principle quantum numbers ($n$, `

## 星数曲线

```mermaid
xychart-beta
    title "ES-Yifan/PINN-Helium-Schroedinger-Eqn-Solver 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `064854b1daf5` · [字段定义](../../DATASET.md)*
