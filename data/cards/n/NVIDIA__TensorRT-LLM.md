# NVIDIA/TensorRT-LLM

⭐ 15,157 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/NVIDIA/TensorRT-LLM) · [官网](https://nvidia.github.io/TensorRT-LLM) · 组织维护

**NVIDIA 开源 LLM/视觉生成推理优化库，在 NVIDIA GPU 上高效运行推理**

TensorRT LLM 是面向 LLM 与视觉生成模型推理的开源优化库：提供面向常用推理操作（attention、GEMM、MoE）的定制内核、Prefill-Decode 分离、Wide Expert Parallelism、Speculative Decoding 等运行时优化，以及基于 PyTorch 的高层 Python LLM API，支持单卡到多卡/多节点部署。Python API 可与 NVIDIA Dynamo、Triton Inference Server 等推理生态组件集成，另含构建 Python/C++ 运行时的组件。面向需要在 NVIDIA GPU 上部署与运行模型推理的开发者。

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

- 提供 PyTorch 架构的高层 Python LLM API，支持单卡到多节点部署
- 包含 attention/GEMM/MoE 等操作的定制内核与 Speculative Decoding、PD 分离等运行时优化
- 支持构建 Python 与 C++ 推理运行时，集成 Dynamo 与 Triton Inference Server

## 适用场景

- 在 NVIDIA GPU 上部署大语言模型推理服务
- 对 MoE、长上下文等模型负载做推理优化
- 搭建多 GPU/多节点的模型服务部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  TensorRT LLM optimizes inference for LLMs and Visual Gen models with specialized kernels for common operations, an 
> L278: TensorRT LLM is an open-sourced library for optimizing LLM and Visual Gen inference. It provides state-of-the-art 
> L280: Architected on PyTorch, TensorRT LLM provides a high-level Python LLM API that supports a wide range of inference 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-LLM 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 14915 --> 15179
    line [14962, 14966, 14974, 14978, 14983, 14986, 14937, 15038, 15064, 15072, 15073, 15075, 15079, 15084, 15087, 15101, 15105, 15108, 15113, 15117, 15122, 15134, 15139, 15146, 15151, 15157, 15157]
```

2026-10-28 14,962 → 2026-12-01 15,157（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `12d93a3d9ad4` · [字段定义](../../DATASET.md)*
