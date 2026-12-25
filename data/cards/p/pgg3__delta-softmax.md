# pgg3/delta-softmax

⭐ 8 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/pgg3/delta-softmax) · [官网](https://papers.guo-ping.com/delta-softmax/) · 个人维护 · 中文 README

**面向研究者的 Delta-Softmax 注意力机制实现：键选择性擦除与常数内存 KV 扩展**

论文 arXiv:2612.20844 的配套代码库，实现 Delta-Softmax Attention 机制，使全注意力支持键选择性擦除，将活跃 KV 内存与序列长度解耦。核心机制包括阈值化余弦核的键擦除、页对齐擦除与 Survival-Time RoPE。提供对冻结 Qwen3.5-9B 的 0.38% 参数适配模块（130 MB）、CUDA Triton 与 Apple Metal 内核、MLX 4-bit/8-bit 量化包，以及 4K–262K 缩放曲线复现脚本与消融实验结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 键选择性擦除：阈值化余弦核（κ>0）实现持久事实零衰减
- 页对齐擦除（B=16）实现 0.0 B/tok 物理页移除的常数内存扩展
- 冻结 Qwen3.5-9B 的 130 MB（33.96M 参数）擦除模块适配
- 提供 CUDA Triton 与 Apple Metal（MLX 4-bit/8-bit）两套运行时

## 适用场景

- 复现论文中 4K–262K 的 KV 内存缩放实验
- 在 Apple Silicon Mac 上以 MLX 量化包运行 Qwen3.5-9B-DeltaSoftmax
- 在固定 KV 内存池下评估长上下文召回能力

## 场景标签

 · 领域:机器学习研究/LLM 注意力机制

## 证据(README 行号)

> L11: **Delta-Softmax Attention** makes full attention key-selectively erasable, decoupling active KV memory from sequenc
> L13: - **Key-Selective Erasure**: Thresholded cosine kernel (κ > 0) gives exponential interference-free erasure with exa
> L14: - **Constant-Memory Scaling**: Page-aligned erasure (B = 16) and Survival-Time RoPE turn soft training decay into 0

## 星数曲线

```mermaid
xychart-beta
    title "pgg3/delta-softmax 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-21 8 → 2026-12-25 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `16ddbada6275` · [字段定义](../../DATASET.md)*
