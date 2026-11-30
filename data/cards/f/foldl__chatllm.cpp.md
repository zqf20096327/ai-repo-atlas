# foldl/chatllm.cpp

⭐ 944 · C++ · MIT · 推送 2026-11-29 · [GitHub](https://github.com/foldl/chatllm.cpp) · 个人维护 · 中文 README

**纯 C++ 本地大模型推理引擎，CPU/GPU 实时对话**

基于 ggml 的纯 C++ 大模型推理实现，支持 1B 到 300B 以上模型的本地实时多模态对话，含 int4/int8 量化、KV cache 优化、流式生成、RAG、LoRA、工具调用、分布式推理与 GPU（Vulkan）加速。提供 Python/JavaScript/C/Nim 绑定与 web demo，支持 OpenAI API，通过 convert.py 将 HF 模型转换为 GGML 量化格式。README 注明为学习性质项目，不接受功能性 PR，仅接受 bug 修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- int4/int8 量化与 CPU/GPU（Vulkan）加速推理
- 支持 RAG、LoRA、工具调用与分布式推理
- 提供 Python/JavaScript/C/Nim 绑定与 web demo
- convert.py 将 HF 格式模型转换为量化 GGML 格式

## 适用场景

- 在没有 GPU 服务器的前提下用 CPU 本地运行量化大模型对话
- 为多种应用通过 Python/C 绑定嵌入本地推理能力
- 对本地模型做 int4/int8 量化实验

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L9: Inference of a bunch of models from less than 1B to more than 300B, for real-time multimodal chat with RAG on your c
> L63: * [x] Accelerated memory-efficient CPU/GPU inference with int4/int8 quantization, optimized KV cache and parallel c
> L73: * [x] Python/JavaScript/C/Nim Bindings, web demo, and more possibilities.

## 星数曲线

```mermaid
xychart-beta
    title "foldl/chatllm.cpp 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-29", "2026-11-30"]
    y-axis "stars" 934 --> 945
    line [935, 937, 938, 935, 941, 942, 943, 942, 943, 944, 944]
```

2026-10-28 935 → 2026-11-30 944（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `2dccbccf4073` · [字段定义](../../DATASET.md)*
