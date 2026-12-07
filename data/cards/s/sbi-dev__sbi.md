# sbi-dev/sbi

⭐ 894 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/sbi-dev/sbi) · [官网](https://sbi.readthedocs.io) · 组织维护

**科研与工程用户的贝叶斯仿真推断 Python 库**

面向科研人员与实践者的仿真推断（SBI）工具包：给定模拟真实过程的 simulator，基于观测数据估计参数的完整后验分布，并量化不确定性、揭示参数间交互。提供低层接口精细控制流程，也提供高层接口快速实现推断任务；实现摊销式与序贯式两类方法（NPE/NLE/NRE/NVI/MNLE 等系列算法），并内置后验验证工具与可视化分析函数。要求 Python 3.11+，GPU 非必需。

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

- 低层/高层两套接口，兼顾控制粒度与易用性
- 实现 NPE/NLE/NRE/NVI/MNLE 等多系列推断算法（摊销式与序贯式）
- 内置后验验证工具与绘图分析函数
- 提供 Pyro/PyMC MCMC 采样器可选扩展

## 适用场景

- 在只有模拟器、无似然函数的场景下做参数估计
- 需要后验分布与不确定性量化而非点估计的科研问题
- 复用训练好的后验估计器处理多组观测（摊销推断）
- 对推断结果做验证与可视化诊断

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: `sbi` is a Python package for simulation-based inference, designed to meet the needs of
> L19: With `sbi`, you can perform parameter inference using Bayesian inference: Given a
> L36: In addition, `sbi` supports a wide range of state-of-the-art inference algorithms (see

## 星数曲线

```mermaid
xychart-beta
    title "sbi-dev/sbi 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-07"]
    y-axis "stars" 875 --> 895
    line [876, 884, 886, 887, 888, 889, 890, 889, 890, 891, 892, 893, 894, 894]
```

2026-11-07 876 → 2026-12-07 894（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `209a14e7e69a` · [字段定义](../../DATASET.md)*
