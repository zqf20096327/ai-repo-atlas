# deepseek-ai/FlashMLA

⭐ 13,382 · C++ · MIT · 推送 2026-12-02 · [GitHub](https://github.com/deepseek-ai/FlashMLA) · 组织维护 · 中文 README

**面向大模型推理的 MLA 稀疏注意力算子库**

DeepSeek 开源的优化注意力算子库，支撑 DeepSeek-V4.1 模型在 NVIDIA GPU 与华为昇腾 NPU 上的推理。包含 token 级稀疏注意力 prefill/decoding 算子（DSA）、融合 norm+RoPE+attention+cast 的单 kernel，以及稠密 attention 的 prefill 与反向传播算子。decoding 仅支持 FP8/FP4 KV cache 格式。通过 git clone 源码编译安装，构建时自动检测 CUDA/昇腾平台。2026.09.30 版本为破坏性变更，移除了 Hopper 架构与前代模型支持，需用旧格式者切换至指定 commit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- token 级稀疏注意力（DSA）的 prefill 与 FP8/FP4 KV cache decoding 算子
- 融合 Q-norm、Q-RoPE、attention、O-RoPE 与 FP8 cast 的单 kernel
- 同时支持 NVIDIA SM100/SM103 GPU 与华为昇腾 950 NPU
- CUDA wheel 基于 abi3，一次编译可跨 PyTorch 2.10+/CPython 3.10+ 使用

## 适用场景

- 为推理 DeepSeek-V4.1 模型接入 MLA 稀疏注意力算子
- 在昇腾 950 NPU 上运行注意力计算
- 为自研推理引擎集成高性能 decoding kernel

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: FlashMLA is DeepSeek's library of optimized attention kernels, powering inference of the DeepSeek-V4.1 model on NVID
> L98: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "deepseek-ai/FlashMLA 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13266 --> 13392
    line [13276, 13281, 13284, 13290, 13296, 13307, 13312, 13319, 13333, 13336, 13342, 13344, 13350, 13356, 13359, 13360, 13363, 13364, 13368, 13369, 13373, 13376, 13380, 13382, 13382]
```

2026-11-24 13,276 → 2026-12-23 13,382（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-27 · 置信度 high · 依据 README sha `3f880b1f4c9c` · [字段定义](../../DATASET.md)*
