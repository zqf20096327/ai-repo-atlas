# NVIDIA/TensorRT-LLM

⭐ 15,289 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/TensorRT-LLM) · [官网](https://nvidia.github.io/TensorRT-LLM) · 组织维护

**在 NVIDIA GPU 上运行 LLM 推理的优化运行时库**

开源的 LLM 与视觉生成模型推理优化库：为 attention、GEMM、MoE 等常见操作提供专用 kernel，含 Prefill-Decode 分离、Wide Expert Parallelism、Speculative Decoding 等运行时优化，提供 Python API 用于定义模型并构建 Python/C++ 推理运行时。2025 年 3 月起完全开源、开发移至 GitHub。README 主体为技术博客与新闻列表，含 KV Cache 管理、4-bit attention、专家并行等主题文章；支持 GPT-OSS、EXAONE 等模型的 Day-0 支持，亦支持扩散模型用于视觉生成。运行依赖 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 48,421 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)

## 能力要点

- 针对 attention/GEMM/MoE 的专用 kernel 与运行时优化（P-D 分离、Wide EP、投机解码）
- 提供 Python API 定义 LLM，并构建 Python 与 C++ 推理运行时
- 支持 GPT-OSS-120B/20B、EXAONE 4.0 等 Day-0 模型支持与视觉生成扩散模型
- 完全开源，开发在 GitHub 进行

## 适用场景

- 在 NVIDIA GPU 上部署和加速大模型推理服务
- 为 MoE/长上下文/Agent 负载做推理调优
- 在 Blackwell/Hopper 等硬件上运行量化（INT8/INT4/AWQ/NVFP4）推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: TensorRT LLM
> L2:  TensorRT LLM optimizes inference for LLMs and Visual Gen models with specialized kernels for common operations, an 
> L283: TensorRT LLM is an open-sourced library for optimizing LLM and Visual Gen inference. It provides state-of-the-art 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-LLM 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 15083 --> 15307
    line [15101, 15105, 15108, 15113, 15117, 15122, 15134, 15139, 15146, 15151, 15157, 15163, 15179, 15192, 15200, 15204, 15213, 15217, 15235, 15248, 15252, 15257, 15260, 15271, 15276, 15289]
```

2026-11-19 15,101 → 2026-12-18 15,289（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3f6e3ba35030` · [字段定义](../../DATASET.md)*
