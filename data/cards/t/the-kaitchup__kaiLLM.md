# the-kaitchup/kaiLLM

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/the-kaitchup/kaiLLM) · [官网](https://kaitchup.substack.com) · 组织维护

**面向 NVIDIA GPU 的低比特 GGUF/kaiPTQ 实验性推理引擎**

kaiLLM 是一个面向 NVIDIA GPU 的实验性推理引擎，运行 GGUF 与 kaiPTQ 格式的低比特量化模型，基于 vLLM 做批处理，复用 llama.cpp/ggml 做 GGUF 推理，暴露 OpenAI 兼容 API。支持投机解码（n-gram/MTP/DSpine/DSpark）、低显存 GPU 的 CPU-RAM 专家卸载，以及可选的近似推理模式。提供 Linux x86-64 与 DGX Spark 源码安装，需要 CUDA 13 兼容的 NVIDIA 驱动与 C++ 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行 GGUF 与 kaiPTQ 混合格式检查点（K-quants/IQ/YAQA/QTIP/ITQ）
- OpenAI 兼容 API 服务器，默认 127.0.0.1:8000
- 支持投机解码（n-gram、MTP、DSpine、DSpark）
- 低显存 GPU 自动 CPU-RAM 专家卸载（如 6 GB RTX 3050）

## 适用场景

- 在消费级 NVIDIA GPU 上运行低比特量化 LLM
- 为本地模型提供 OpenAI 兼容 API 服务
- 在 DGX Spark 等 GB10 设备上部署推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: kaiLLM is an experimental inference engine for GGUF and kaiPTQ models on
> L8: NVIDIA GPUs. It uses vLLM for batching, parts of llama.cpp and ggml for GGUF
> L9: inference, and exposes an OpenAI-compatible API.

## 星数曲线

```mermaid
xychart-beta
    title "the-kaitchup/kaiLLM 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19"]
    y-axis "stars" 22 --> 30
    line [23, 24, 27, 28, 29, 29]
```

2026-12-05 23 → 2026-12-19 29（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6b554366e02a` · [字段定义](../../DATASET.md)*
