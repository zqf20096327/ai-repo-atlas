# antonellof/frink

⭐ 71 · Rust · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**纯 Rust 实现的 GGUF 本地推理引擎与 OpenAI 兼容服务器**

用 Rust 从零实现的 GGUF 推理引擎：自带加载器、量化内核、注意力与专家路由，不绑定 llama.cpp 或 ggml。支持稠密与 MoE 架构、CPU/Apple Metal/CUDA 后端、投机解码、GBNF/JSON schema 结构化输出、工具调用解析，并提供 OpenAI 兼容 API 服务器与网页版 Studio UI。定位为 llama.cpp 的 drop-in 替代，提供 parity 校验与基准对比；基准页公开落后于 llama.cpp 的数据。通过安装脚本、crates.io 或源码分发，预编译覆盖 macOS arm64 与 Linux x86_64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现加载器与量化内核，单一二进制无 Python 依赖
- 支持 MoE、K-quants/IQ/MXFP4 量化、投机解码与结构化输出
- OpenAI 兼容服务器，另含 Anthropic 与 Responses API
- frink parity 命令与 CI 对比 libllama 的 tokens/logits 校验

## 适用场景

- 在本地 CPU 或 Apple Silicon 上加载 GGUF 模型推理
- 以 OpenAI 兼容接口在本机起一个 LLM 服务
- 与 llama.cpp 做同机同模型的基准对比与数值校验
- 作为 Rust 库在项目中嵌入 GGUF 推理能力

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A pure-Rust GGUF inference engine. Dense and MoE, on CPU, Apple Metal, or CUDA.**
> L25: Frink loads GGUF checkpoints and runs them on the hardware you already
> L45: - **An OpenAI-compatible server**, plus the Anthropic and Responses

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-26", "2026-11-29"]
    y-axis "stars" 61 --> 73
    line [62, 63, 64, 62, 67, 69, 70, 71, 72, 71, 71]
```

2026-10-27 62 → 2026-11-29 71（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `be8225495279` · [字段定义](../../DATASET.md)*
