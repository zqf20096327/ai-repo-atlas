# the-kaitchup/kaiLLM

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/the-kaitchup/kaiLLM) · [官网](https://kaitchup.substack.com) · 个人维护

**NVIDIA GPU 上的低比特 GGUF/kaiPTQ 实验性推理引擎**

基于 vLLM 构建并复用部分 llama.cpp/ggml 代码的实验性推理引擎，在 NVIDIA GPU 上运行 GGUF 与 kaiPTQ 格式的量化模型，提供 OpenAI 兼容 API。支持 MTP 投机解码、`--consensus` 单次多流解码、CPU-RAM 专家卸载、多 GPU 张量并行，并记录从 RTX 3050（6 GB）到 RTX PRO 6000、DGX Spark 的基准数据。README 明确标注为 experimental，kaiPTQ checkpoint 需兼容的运行时；Linux x86-64 需 Python 3.9+、C++ 编译器与兼容 CUDA 13 的驱动，另提供 Windows `install.ps1`。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 vLLM 的批处理推理，复用 llama.cpp/ggml 做 GGUF 推理
- OpenAI 兼容 API，支持 K-quants/IQ 及 kaiPTQ（YAQA/QTIP/ITQ）格式
- MTP 投机解码、`--consensus` 并行解码、CPU-RAM 专家卸载与多 GPU 张量并行
- 覆盖从 6 GB RTX 3050 到 RTX PRO 6000 / DGX Spark 的 GPU 基准数据

## 适用场景

- 在消费级 NVIDIA GPU 上本地运行低比特量化 LLM 并通过 OpenAI 兼容 API 提供服务
- 对比不同量化 checkpoint 在自己 GPU 上的解码吞吐后再选型
- 需要 kaiPTQ checkpoint 专用运行时的场景

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: kaiLLM is an experimental inference engine for GGUF and kaiPTQ models on
> L8: NVIDIA GPUs. It uses vLLM for batching, parts of llama.cpp and ggml for GGUF
> L9: inference, and exposes an OpenAI-compatible API.
> L193: kaiLLM supports standard GGUF types such as K-quants and IQ formats, plus
> L195: kaiPTQ checkpoints require a compatible runtime.

## 星数曲线

```mermaid
xychart-beta
    title "the-kaitchup/kaiLLM 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 22 --> 34
    line [23, 24, 27, 28, 29, 30, 31, 33]
```

2026-12-05 23 → 2026-12-24 33（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f4385811634c` · [字段定义](../../DATASET.md)*
