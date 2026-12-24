# antonellof/frink

⭐ 78 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**给本地运行 GGUF 模型的开发者提供纯 Rust 推理引擎与兼容服务器**

以 Rust 从零实现的 GGUF 推理引擎：自带加载器、量化 kernel、注意力与专家路由，覆盖稠密与 MoE 架构（支持 117 种架构的数值校验），运行在 CPU、Apple Metal 或 CUDA 上。提供单二进制 CLI（download/bench/quantize/imatrix 等）与 OpenAI/Anthropic/Responses 兼容服务器，支持连续批处理、投机解码、结构化输出、工具调用解析与嵌入/重排。定位为 llama.cpp 的 drop-in，README 公布了各后端与 llama.cpp 的对比基准数据。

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

- 纯 Rust 实现，不绑定或封装 llama.cpp/ggml，单二进制无 Python
- OpenAI 兼容服务器，另支持 Anthropic 与 Responses API
- 支持 MoE GPU 路由、投机解码、GBNF/JSON schema 结构化输出
- frink parity 对 libllama 做逐 token/logit 数值比对并纳入 CI

## 适用场景

- 在本地 CPU/Metal/CUDA 机器上运行 GGUF 量化模型
- 用 OpenAI 兼容端点为本地模型搭建服务供客户端调用
- 与 llama.cpp 在同机同模型上做吞吐与数值一致性对比
- 面向 agent 场景的本地推理，需要解析多格式工具调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A pure-Rust GGUF inference engine. Dense and MoE, on CPU, Apple Metal, or CUDA.**
> L25: Frink loads GGUF checkpoints and runs them on the hardware you already
> L46: - **An OpenAI-compatible server**, plus the Anthropic and Responses

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 70 --> 79
    line [72, 71, 72, 73, 74, 75, 77, 78, 78]
```

2026-11-25 72 → 2026-12-24 78（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `523824e67eac` · [字段定义](../../DATASET.md)*
