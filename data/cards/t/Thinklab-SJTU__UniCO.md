# Thinklab-SJTU/UniCO

⭐ 18 · Python · 推送 2026-12-23 · [GitHub](https://github.com/Thinklab-SJTU/UniCO) · 组织维护 · 中文 README

**ICLR 2025 论文实现：将组合优化问题归约为矩阵编码 TSP 统一求解**

UniCO 是 ICLR 2025 论文的官方实现，提供 MatPOENet（强化学习序列模型）、MatDIFFNet（扩散生成模型）与 UniCO-DIMES 三个神经 TSP 求解器，将 ATSP、HCP、SAT 等组合优化问题归约为距离矩阵形式的通用 TSP 后求解，实验覆盖 ATSP、2DTSP 及 HCP/SAT 分布的通用 TSP。代码部分基于 MatNet、T2TCO、DIMES 的代码基础开发，提供 PyTorch 与 Jittor 双框架实现、预训练权重和测试数据集。面向神经组合优化方向的研究者，用于复现论文实验与开展后续研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MatPOENet、MatDIFFNet、UniCO-DIMES 三个神经求解器实现
- 同时提供 PyTorch 与 Jittor 两种框架版本
- 提供预训练权重与完整测试数据集
- ATSP/HCP/SAT 归约为通用 TSP 的三步学习框架

## 适用场景

- 复现 ICLR 2025 UniCO 论文的实验结果
- 在自己的组合优化研究上微调或扩展神经 TSP 求解器
- 获取 ATSP/HCP/SAT 等问题的测试数据做基线对比

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: This is the official implementation of our **ICLR 2025** paper "UniCO: On Unified Combinatorial Optimization via Pro
> L8: **Abstract:** Various neural solvers have been devised for combinatorial optimization (CO), which are often tailored
> L16: This repository provides the implementation of **MatPOENet**, **MatDIFFNet** and **UniCO-DIMES**, which is in part 

## 星数曲线

```mermaid
xychart-beta
    title "Thinklab-SJTU/UniCO 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-24 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d01030fa948e` · [字段定义](../../DATASET.md)*
