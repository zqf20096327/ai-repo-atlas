# NVIDIA/TensorRT-LLM

⭐ 15,315 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/NVIDIA/TensorRT-LLM) · [官网](https://nvidia.github.io/TensorRT-LLM) · 组织维护

**为开发者在 NVIDIA GPU 上高效运行 LLM 推理的优化库**

TensorRT LLM 是开源的 LLM 与视觉生成模型推理优化库，提供 Python API 定义模型，并包含面向注意力、GEMM、MoE 等常见算子的定制内核，以及 Prefill-Decode 分离、宽专家并行、投机解码等运行时优化，用于在 NVIDIA GPU 上执行推理。它还包含构建 Python 与 C++ 运行时的组件以编排推理执行。README 主要由技术博客与新闻列表构成，安装方式在可见行号范围内未展示。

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

- 提供 Python API 定义 LLM，并生成 Python/C++ 推理运行时
- 内置定制内核（attention/GEMM/MoE）与投机解码、PD 分离等运行时优化
- 支持视觉生成扩散模型与多种开源模型（如 GPT-OSS、Llama、DeepSeek）
- 针对 Blackwell/H200/Jetson 等 NVIDIA GPU 平台提供优化与分支

## 适用场景

- 在 NVIDIA GPU 上部署高吞吐 LLM 推理服务
- 对 DeepSeek/Llama 等开源模型做推理加速
- 在 Jetson AGX Orin 等边缘设备上运行 LLM

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  TensorRT LLM optimizes inference for LLMs and Visual Gen models with specialized kernels for common operations, an 
> L286: TensorRT LLM is an open-sourced library for optimizing LLM and Visual Gen inference. It provides state-of-the-art 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-LLM 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 15093 --> 15335
    line [15113, 15117, 15122, 15134, 15139, 15146, 15151, 15157, 15163, 15179, 15192, 15200, 15204, 15213, 15217, 15235, 15248, 15252, 15257, 15260, 15271, 15276, 15289, 15299, 15308, 15315]
```

2026-11-22 15,113 → 2026-12-21 15,315（+202）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cd3ac5a0b502` · [字段定义](../../DATASET.md)*
