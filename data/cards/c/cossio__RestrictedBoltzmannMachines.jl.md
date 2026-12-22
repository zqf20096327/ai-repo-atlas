# cossio/RestrictedBoltzmannMachines.jl

⭐ 25 · Julia · MIT · 推送 2026-12-01 · [GitHub](https://github.com/cossio/RestrictedBoltzmannMachines.jl) · 个人维护

**Julia 研究者训练与采样 RBM 的程序库**

Julia 语言编写的受限玻尔兹曼机（RBM）训练与采样库。支持 Binary、Spin、Potts、Gaussian 及多种 ReLU 变体单元类型，训练方法涵盖 PCD、CD 与 PTT，提供 Gibbs 与 Metropolis-Hastings 采样、配分函数估计（精确/AIS）与似然评估，另支持 Centered/Standardized RBM 变体。GPU 加速依赖 CUDA.jl。包已注册进 Julia 通用注册表，用户主要来自科研领域，README 列出多篇使用该包发表的论文并提供引用条目。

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

- 9 种可见/隐藏层类型可任意组合构建 RBM
- PCD/CD/PTT 三种训练方法与 Optimisers.jl 优化器、L1/L2 正则
- Gibbs 采样与任意温度 Metropolis-Hastings 采样
- CUDA.jl 实现 GPU 加速，兼容 Adapt.jl 接口

## 适用场景

- 在 MNIST 等二值数据上训练 Binary RBM 并生成样本
- 科研中估计 RBM 配分函数与对数似然
- 训练 Centered/Standardized RBM 以改善训练稳定性

## 场景标签

 · 领域:机器学习/科研计算

## 证据(README 行号)

> L7: A Julia package for training and sampling Restricted Boltzmann Machines (RBMs) — a class of probabilistic generative
> L61: - **Training**: `train!` with customizable optimizer (via Optimisers.jl), regularization (L1, L2 on weights/fields)
> L62: - **Sampling**: `sample_v_from_v`, `sample_h_from_v`, `sample_v_from_h` — Gibbs sampling; `metropolis` — Metropolis

## 星数曲线

```mermaid
xychart-beta
    title "cossio/RestrictedBoltzmannMachines.jl 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-05", "2026-12-22"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-23 24 → 2026-12-22 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5544cb0bc880` · [字段定义](../../DATASET.md)*
