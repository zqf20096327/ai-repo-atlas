# IBM/aihwkit-lightning

⭐ 51 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/IBM/aihwkit-lightning) · [官网](https://aihwkit-lightning.readthedocs.io) · 组织维护

**面向模拟存内计算硬件的规模化感知训练工具包**

IBM Research 开发的硬件感知训练工具包，在 PyTorch 中以 drop-in 层替换方式模拟模拟存内计算（AIMC）硬件的非理想性，包括权重/输出噪声注入、DAC/ADC 量化与权重裁剪，并提供 CUDA 与 Triton 内核加速及多 tile 大矩阵切分。适用于需要在模拟硬件非理想条件下训练大参数模型的研究与工程团队，可导出模型至 IBM 的 AIHWKIT 做详细仿真分析；triton 模式当前为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 PyTorch 层替换方式做 AIMC 硬件感知训练
- 提供 CUDA 与 Triton 内核，支持 V100/A100/H100
- 支持多 tile 切分大权重矩阵
- 模型可导出至 AIHWKIT 进行仿真分析

## 适用场景

- 在模拟存内计算硬件假设下训练大语言模型
- 为 AIMC 部署前的模型做噪声与量化仿真训练
- 训练后将模型导出至 AIHWKIT 做推理仿真分析

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: **A fast and scalable toolkit for hardware-aware training of large neural networks on Analog In-Memory Computing (AI
> L10: AIHWKIT-Lightning is a streamlined, performance-optimized toolkit designed for efficient hardware-aware training of
> L21: - **🔧 Easy Integration**: Drop-in replacement for PyTorch layers with minimal code changes

## 星数曲线

```mermaid
xychart-beta
    title "IBM/aihwkit-lightning 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-20", "2026-11-28", "2026-12-04"]
    y-axis "stars" 48 --> 52
    line [50, 49, 50, 51, 51]
```

2026-11-01 50 → 2026-12-04 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0b6870ae49df` · [字段定义](../../DATASET.md)*
