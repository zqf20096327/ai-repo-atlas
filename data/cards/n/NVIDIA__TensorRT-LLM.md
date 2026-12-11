# NVIDIA/TensorRT-LLM

⭐ 15,235 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/NVIDIA/TensorRT-LLM) · [官网](https://nvidia.github.io/TensorRT-LLM) · 组织维护

**NVIDIA GPU 上的 LLM 推理优化库，供开发者高效运行大模型**

开源库，通过专用内核（attention/GEMM/MoE 等）与运行时算法优化（Prefill-Decode 分离、宽专家并行、投机解码等）在 NVIDIA GPU 上执行 LLM 与视觉生成模型推理。提供 Python API 定义模型，并包含构建 Python 与 C++ 推理运行时的组件，可搭配 Triton Inference Server 部署，支持量化、KV Cache 管理与多 GPU 并行。面向需要在 NVIDIA GPU 上部署推理服务的开发者，README 主体为技术博客与新闻索引，安装文档在外部链接中。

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

- 提供 Python API 定义 LLM，含 Python 与 C++ 推理运行时组件
- 包含 attention/GEMM/MoE 专用内核及投机解码、PD 分离等运行时优化
- 支持 NVIDIA Blackwell/H100/H200 等多代 GPU 与量化推理
- 支持 LLM 与视觉生成（扩散模型）推理

## 适用场景

- 在 NVIDIA GPU 集群上部署大模型推理服务
- 优化 DeepSeek/Llama 等开源模型的推理吞吐与延迟
- 构建 Agent 应用的后端推理引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  TensorRT LLM optimizes inference for LLMs and Visual Gen models with specialized kernels for common operations, an 
> L283: TensorRT LLM is an open-sourced library for optimizing LLM and Visual Gen inference. It provides state-of-the-art 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-LLM 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 15056 --> 15251
    line [15072, 15073, 15075, 15079, 15084, 15087, 15101, 15105, 15108, 15113, 15117, 15122, 15134, 15139, 15146, 15151, 15157, 15163, 15179, 15192, 15200, 15204, 15213, 15217, 15235, 15235]
```

2026-11-12 15,072 → 2026-12-11 15,235（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `573709852125` · [字段定义](../../DATASET.md)*
