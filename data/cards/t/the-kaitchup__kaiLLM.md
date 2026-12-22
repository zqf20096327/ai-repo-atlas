# the-kaitchup/kaiLLM

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/the-kaitchup/kaiLLM) · [官网](https://kaitchup.substack.com) · 组织维护

**面向开发者的低比特 GGUF/kaiPTQ 模型推理引擎**

构建于 vLLM 之上、复用部分 llama.cpp/ggml 组件的实验性推理引擎，在 NVIDIA GPU 上运行 GGUF 与 kaiPTQ 格式模型，暴露 OpenAI 兼容 API。支持张量并行、MTP 投机解码、前缀缓存、推理/工具调用解析器，覆盖从 6 GB RTX 3050 到 RTX PRO 6000、DGX Spark 的多代 GPU 架构（Turing sm_75 至 Blackwell sm_120）。安装需 CUDA 13 兼容驱动、C++ 编译器，Linux x86-64 从源码安装，另有实验性 Windows 原生支持。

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

- OpenAI 兼容 API，基于 vLLM 批处理与 llama.cpp/ggml 的 GGUF 推理
- 支持 K-quants、IQ 及混合 GGUF/YAQA/QTIP/ITQ 张量的 kaiPTQ 检查点
- 多 GPU 架构覆盖：GTX 1660 SUPER 至 RTX PRO 6000、DGX Spark
- 张量并行（--tensor-parallel-size）、MTP 投机解码与实验性 --consensus 并行解码

## 适用场景

- 在低显存消费级 GPU（如 6 GB RTX 3050）上本地运行量化模型
- 通过 OpenAI 兼容 API 在自有多卡 GPU 服务器上部署 GGUF 模型服务
- 对同一模型在不同 NVIDIA GPU 上做量化推理性能基准测试

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: kaiLLM is an experimental inference engine for GGUF and kaiPTQ models on
> L9: inference, and exposes an OpenAI-compatible API.
> L188: kaiLLM supports standard GGUF types such as K-quants and IQ formats, plus

## 星数曲线

```mermaid
xychart-beta
    title "the-kaitchup/kaiLLM 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22"]
    y-axis "stars" 22 --> 31
    line [23, 24, 27, 28, 29, 30]
```

2026-12-05 23 → 2026-12-22 30（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `48a7d26d4e8f` · [字段定义](../../DATASET.md)*
