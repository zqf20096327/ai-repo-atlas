# antonellof/frink

⭐ 77 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**纯 Rust 的 GGUF 本地 LLM 推理引擎，含 OpenAI 兼容服务**

Frink 以纯 Rust 实现 GGUF 模型加载、量化内核、注意力与专家路由，支持稠密与 MoE 模型，运行于 CPU、Apple Metal 或 CUDA。提供单二进制 CLI（download/bench/quantize/gguf-split 等）、OpenAI/Anthropic 兼容服务器（连续批处理、KV 共享、推测解码、结构化输出、工具调用解析）、嵌入与重排，以及 Web UI（Frink Studio）与 Rust 库（frink-inference）。面向需要在自有硬件上运行 GGUF 模型的开发者。README 公布与 llama.cpp 的对比数据，CUDA/CPU 性能落后于 llama.cpp。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现，不绑定 llama.cpp/ggml，单二进制无 Python
- OpenAI/Anthropic/Responses 兼容服务器，支持连续批处理与 KV 复用
- 支持 K-quants/IQ/MXFP4 量化与 MoE GPU 路由、推测解码
- frink parity 与 llama.cpp 做逐 token/logit 一致性校验

## 适用场景

- 在本地 CPU/Metal/CUDA 硬件上运行 GGUF 模型推理
- 为 Agent 应用提供兼容 OpenAI API 的本地推理服务
- 与 llama.cpp 在同机同模型上做基准对比
- 以 Rust 库形式嵌入自有项目

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A pure-Rust GGUF inference engine. Dense and MoE, on CPU, Apple Metal, or CUDA.**
> L25: Frink loads GGUF checkpoints and runs them on the hardware you already
> L46: - **An OpenAI-compatible server**, plus the Anthropic and Responses

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-21"]
    y-axis "stars" 70 --> 78
    line [72, 71, 72, 73, 74, 75, 77]
```

2026-11-22 72 → 2026-12-21 77（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `644eefe616c4` · [字段定义](../../DATASET.md)*
