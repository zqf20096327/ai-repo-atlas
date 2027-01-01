# NVIDIA/TensorRT-LLM

⭐ 15,428 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/NVIDIA/TensorRT-LLM) · [官网](https://nvidia.github.io/TensorRT-LLM) · 组织维护

**LLM 与视觉生成模型在 NVIDIA GPU 上的推理优化库**

TensorRT LLM 是 NVIDIA 开源的推理优化库：为 LLM 与 Visual Gen（含扩散模型）推理提供针对常见算子（attention、GEMM、MoE 等）的定制 kernel 与运行时算法优化（Prefill-Decode 分离、宽专家并行、投机解码、KV Cache 管理与压缩等）。提供 Python API 定义模型，并包含构建 Python 与 C++ 推理运行时、编排推理执行的组件，也可配合 Triton Inference Server 部署。面向在 NVIDIA GPU 上部署大模型推理的开发者，README 主体为技术博客与新闻索引，安装细节在文档中。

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

- 针对 attention/GEMM/MoE 等常见算子的定制 kernel
- 运行时算法优化：Prefill-Decode 分离、投机解码、专家并行
- Python API 定义 LLM，含 Python 与 C++ 运行时组件
- 支持扩散模型视觉生成（2025/04 起支持）

## 适用场景

- 在 NVIDIA GPU 上部署高性能 LLM 推理服务
- 优化 DeepSeek/Llama/Mixtral 等开源模型的推理吞吐与延迟
- 部署视觉生成（扩散）模型的加速推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  TensorRT LLM optimizes inference for LLMs and Visual Gen models with specialized kernels for common operations, an 
> L286: TensorRT LLM is an open-sourced library for optimizing LLM and Visual Gen inference. It provides state-of-the-art 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-LLM 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15137 --> 15454
    line [15163, 15179, 15192, 15200, 15204, 15213, 15217, 15235, 15248, 15252, 15257, 15260, 15271, 15276, 15289, 15299, 15308, 15315, 15329, 15341, 15351, 15359, 15368, 15383, 15405, 15426, 15428]
```

2026-12-02 15,163 → 2027-01-01 15,428（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e32cc737a3ba` · [字段定义](../../DATASET.md)*
