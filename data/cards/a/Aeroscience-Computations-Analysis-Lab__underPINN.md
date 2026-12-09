# Aeroscience-Computations-Analysis-Lab/underPINN

⭐ 41 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/Aeroscience-Computations-Analysis-Lab/underPINN) · [官网](http://docs.underpinn.dev/) · 组织维护

**面向科研的 JAX 物理信息神经网络（PINN）可扩展求解框架**

基于 JAX + Flax + Optax 的模块化 PINN 研究引擎：将经典配点法与 FBPINN 有限基分解、注意力增强网络、残差自适应加权/重采样、时间推进迁移学习、可学习人工黏性激波捕捉、非牛顿血流变与反问题求解组合在一个流水线中，全部经 XLA JIT 编译，可在 CPU/GPU/TPU 上运行。配套 l ax.scan 融合训练核、L-BFGS 精修、断点续训（RestartManager 与 resume CLI）以及覆盖 Burgers、扩散、波、Helmholtz、不可压/可压 Navier-Stokes、湍流模型等十余类 PDE 的算例库。面向科学与工程计算科研人员。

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
- 神经算子支持：FNO1D/FNO2D、DeepONet、CViT，跨初值/PDE 参数分布泛化
- 自适应训练机制：RAR/RAD/QR-DEIM 重采样、RBA 加权、因果训练、可学习人工黏性
- restart/resume 断点续训系统与 10 余类 PDE 算例库

## 适用场景

- 血流动力学（Carreau 血液流变、AAA 案例仿真）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2: > A modular, GPU-accelerated Physics-Informed Neural Network framework built on JAX + Flax + Optax
> L6: underPINN is a research-grade PINN engine that combines classical collocation-based PINNs with Finite Basis decompos

## 星数曲线

```mermaid
xychart-beta
    title "Aeroscience-Computations-Analysis-Lab/underPINN 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-22", "2026-12-02", "2026-12-09"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-10 38 → 2026-12-09 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bff190d5487b` · [字段定义](../../DATASET.md)*
