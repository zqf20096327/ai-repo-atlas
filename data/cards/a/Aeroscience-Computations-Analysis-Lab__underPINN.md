# Aeroscience-Computations-Analysis-Lab/underPINN

⭐ 42 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Aeroscience-Computations-Analysis-Lab/underPINN) · [官网](http://docs.underpinn.dev/) · 组织维护

**给科研人员做物理信息神经网络求解 PDE 的 JAX 框架**

基于 JAX + Flax + Optax 的模块化物理信息神经网络（PINN）引擎，将传统配点法 PINN 与 FBPINN 域分解、注意力网络、KAN、PINNsFormer/PINNMamba 序列模型及神经算子（FNO/DeepONet/CViT）统一在同一接口下。训练侧提供 lax.scan 融合核、RAR/RAD 自适应重采样、可学习人工黏性、Gauss-Newton/L-BFGS 优化与 RestartManager 断点续训，经 XLA 在 CPU/GPU/TPU 上 JIT 编译运行。内置 Burgers、波动、Helmholtz、Navier-Stokes、RANS k-ε 等 PDE 库与算子学习示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种网络架构：MLP/GatedMLP/FourierMLP/FBPINN/KAN/PirateNet/PINNsFormer/PINNMamba
- 神经算子支持：FNO 1D-3D、DeepONet、PODDeepONet、CViT，经 network.type 配置选择
- 训练机制：RAR/RAD/QR-DEIM-R 自适应重采样、RBA 加权、可学习人工黏性、时间步进迁移学习
- RestartManager 断点保存与 resume CLI，自动关闭 XLA 预分配 GPU 显存

## 适用场景

- 求解正问题：用 PINN/算子学习拟合 Burgers、波动、Navier-Stokes 等方程
- 做反问题：从数据反推热扩散率等物理参数
- 长时间非定常流动模拟：窗口化时间步进迁移学习
- 在 GPU/TPU 上批量训练与断点续训大规模 PDE 约束学习任务

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2: > A modular, GPU-accelerated Physics-Informed Neural Network framework built on JAX + Flax + Optax
> L6: underPINN is a research-grade PINN engine that combines classical collocation-based PINNs with Finite Basis decompos
> L60: ### PDE Library

## 星数曲线

```mermaid
xychart-beta
    title "Aeroscience-Computations-Analysis-Lab/underPINN 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-02", "2026-12-10", "2026-12-19"]
    y-axis "stars" 38 --> 43
    line [39, 40, 41, 42, 42]
```

2026-11-20 39 → 2026-12-19 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `76f21b8afec7` · [字段定义](../../DATASET.md)*
