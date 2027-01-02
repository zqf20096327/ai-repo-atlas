# soran-ghaderi/torchebm

⭐ 122 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/soran-ghaderi/torchebm) · [官网](https://soran-ghaderi.github.io/torchebm/) · 个人维护

**科研用 PyTorch 生成建模库：训练 EBM/扩散/流匹配并从噪声采样**

基于 PyTorch 的生成建模库，以仿真无关（simulation-free）方式训练并从噪声生成样本。将训练流程拆为模型、插值、配对、目标、采样器、积分器六个可组合组件，覆盖能量模型（EBM）、扩散模型、流匹配、Schödinger bridge 及多种一步生成方法；内置 Langevin、HMC、黎曼流形 HMC 等 MCMC 采样器与 Runge-Kutta/Leapfrog 等数值积分器，支持 CUDA 内核与混合精度。通过 pip 安装，附分层示例目录，MIT 许可，面向生成模型研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种训练目标（CD、各类 score matching、flow/equilibrium/energy matching 等）可跨模型族复用
- 8 种采样器与 13 种数值积分器（含自适应步长 Dopri5/Dopri8、辛几何 Leapfrog）
- 插值与最优传输配对组件（Sinkhorn/ExactOT/Unbalanced 配对）
- DiT 预设、ClassifierFreeGuidance、ReplayBuffer、CUDA 内核与混合精度

## 适用场景

- 训练能量模型并用 MCMC 采样器从能量景观生成样本
- 在统一组件体系下对比不同流匹配/扩散训练目标
- 用 minibatch 最优传输配对改进流匹配训练
- 复现 CD、score matching、rectified flow 等已发表方法

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L29:  Scalable generative modeling in PyTorch
> L38: Train generative models in PyTorch and generate new samples from noise. Train your first flow or compare training o

## 星数曲线

```mermaid
xychart-beta
    title "soran-ghaderi/torchebm 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 118 --> 123
    line [119, 120, 121, 122, 122]
```

2026-12-03 119 → 2027-01-02 122（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7fc24ff4f455` · [字段定义](../../DATASET.md)*
