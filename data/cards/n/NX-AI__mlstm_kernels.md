# NX-AI/mlstm_kernels

⭐ 99 · Jupyter Notebook · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/NX-AI/mlstm_kernels) · [官网](https://arxiv.org/abs/2503.14376) · 组织维护

**为研究者提供快速 mLSTM 训练与推理 Triton 核函数库**

该库提供 mLSTM 的训练与推理 Triton 核函数，基于 Tiled Flash Linear Attention（TFLA）实现 chunkwise 并行。库内含 JAX、PyTorch 原生实现及 Triton 核三个顶层模块，支持 chunkwise、parallel、recurrent 三类核；通过可配置的 PyTorch backend 模块可将 mLSTM 核接入用户自有模型，并自动在训练/推理模式间切换。另附可扩展的运行时基准测试库和完整的 mLSTM Huggingface 模型。安装经 pip 或克隆仓库，需准备 conda 环境；运行基准需较大 GPU 显存，JAX 测试仅在 NVIDIA H100 上验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 JAX、PyTorch、Triton 三类 mLSTM 实现及 TFLA chunkwise 核
- backend 模块可配置接入自有模型并自动切换训练/推理核
- 内置可扩展的运行时与 GPU 显存基准测试库
- 附完整 mLSTM Huggingface 模型与 demo notebook

## 适用场景

- 在自己的语言模型中集成 mLSTM 核做训练与推理
- 对核函数或模型做运行时与显存基准测试
- 文本生成推理中使用 recurrent step 核

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: This library provides fast and efficient mLSTM training and inference Triton kernels.
> L21: - `torch`: Contains PyTorch native implementations of the mLSTM, as well the Triton integrations for PyTorch. It al
> L68: ### Option 1 (Recommended): Use via backend module

## 星数曲线

```mermaid
xychart-beta
    title "NX-AI/mlstm_kernels 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-13", "2026-12-24", "2026-12-26"]
    y-axis "stars" 95 --> 100
    line [96, 97, 98, 99, 99]
```

2026-11-27 96 → 2026-12-26 99（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `671712d17083` · [字段定义](../../DATASET.md)*
