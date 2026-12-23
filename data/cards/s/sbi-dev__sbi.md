# sbi-dev/sbi

⭐ 904 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sbi-dev/sbi) · [官网](https://sbi.readthedocs.io) · 组织维护

**面向科研与工程者的仿真推断 Python 库：估计参数后验分布**

基于 PyTorch 的 simulation-based inference 工具包：给定仿真器与观测数据，用神经网络方法（NPE/SNPE、NLE/SNLE、NRE/SNRE、SNVI、MNLE、FMPE、NPSE、Simformer 等）估计仿真器参数的完整后验分布，并量化不确定性。提供低层细粒度控制与高层易用接口两类 API，内置后验验证工具与可视化分析函数。安装要求 Python 3.11+，GPU 非必需；Pyro 与 PyMC MCMC 采样器为可选扩展。以 PyPI/conda 等方式分发，Apache-2.0 许可，附 JOSS 论文与 Jupyter 教程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现多种推断算法：NPE/SNPE、NLE、NRE、SNVI、MNLE、FMPE、NPSE、Simformer 等
- 摊销方法可跨观测复用后验估计器，顺序方法优化仿真次数
- 内置后验验证与可视化分析工具
- 可选集成 Pyro 与 PyMC 的 HMC/NUTS/Slice 采样器

## 适用场景

- 用仿真模型做参数估计并量化不确定性
- 对单个观测做减少仿真次数的顺序推断
- 验证推断得到的后验分布是否准确
- 复现论文中的 likelihood-free 推断方法

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: `sbi` is a Python package for simulation-based inference, designed to meet the needs of
> L19: With `sbi`, you can perform parameter inference using Bayesian inference: Given a
> L20: simulator that models a real-world process, SBI estimates the full posterior

## 星数曲线

```mermaid
xychart-beta
    title "sbi-dev/sbi 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 888 --> 905
    line [889, 890, 891, 892, 893, 894, 893, 895, 896, 898, 899, 900, 901, 902, 903, 904, 904]
```

2026-11-24 889 → 2026-12-23 904（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `817811835cc6` · [字段定义](../../DATASET.md)*
