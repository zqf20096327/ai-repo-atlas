# Aeroscience-Computations-Analysis-Lab/underPINN

⭐ 41 · Python · GPL-3.0 · 推送 2026-11-12 · [GitHub](https://github.com/Aeroscience-Computations-Analysis-Lab/underPINN) · [官网](http://docs.underpinn.dev/) · 组织维护

**科研用户的 JAX 物理信息神经网络（PINN）求解框架**

基于 JAX + Flax + Optax 的模块化 PINN 引擎，将经典配点法 PINN 与 FBPINN 域分解、注意力网络、KAN、残差自适应加权/重采样、冲击捕捉（可学习人工粘性）、反问题求解、时间步进迁移学习与断点续训系统组合在一起，经 XLA 在 CPU/GPU/TPU 上 JIT 编译并可微。内置 PDE 案例库覆盖 Burgers、扩散、波动、Helmholtz、不可压/可压 Navier-Stokes、湍流模型、Carreau 血液流变学及若干 ODE，另提供 FNO/DeepONet/CViT 神经算子与对应求解器、示例与 CLI。面向求解偏微分方程约束学习问题的研究者。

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

- 多种网络架构可配置：MLP/GatedMLP/FourierMLP/FBPINN/PirateNet/PINNsFormer/PINNMamba/KAN
- 神经算子支持：FNO1D/2D、DeepONet、CViT，配 OperatorLoss/DeepONetLoss 求解器
- 训练机制：lax.scan 融合内核、RAR/RAD/QR-DEIM 自适应重采样、L-BFGS 精修、因果训练
- RestartManager 断点续训与 resume CLI，自动关闭 XLA 预分配按需增长显存

## 适用场景

- 求解正/逆问题，如从数据反推热扩散系数
- 研究长时间非定常流动的窗口式时间步进迁移学习
- 训练跨初始条件/参数分布泛化的神经算子
- 复现激波捕捉与激波-边界层干扰等可压缩流算例

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2: > A modular, GPU-accelerated Physics-Informed Neural Network framework built on JAX + Flax + Optax
> L6: underPINN is a research-grade PINN engine that combines classical collocation-based PINNs with Finite Basis decompos

## 星数曲线

```mermaid
xychart-beta
    title "Aeroscience-Computations-Analysis-Lab/underPINN 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-22", "2026-12-02", "2026-12-07"]
    y-axis "stars" 36 --> 42
    line [37, 38, 39, 40, 41, 41]
```

2026-11-07 37 → 2026-12-07 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1242026475d3` · [字段定义](../../DATASET.md)*
