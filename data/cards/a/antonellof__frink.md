# antonellof/frink

⭐ 75 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**纯 Rust 实现的 GGUF 推理引擎，CPU/Metal/CUDA 运行本地模型**

Frink 读取 GGUF 权重，在 CPU、Apple Metal 或 CUDA 上运行稠密与 MoE 模型，不绑定 llama.cpp 也不封装 ggml：加载器、量化内核、注意力与专家路由均为 Rust 实现。提供 OpenAI 兼容服务器及 Anthropic/Responses API、GBNF/JSON schema 结构化输出、投机解码、嵌入与重排序。命令与 llama.cpp 拼写一致，`frink parity` 逐 token 比对数值。安装脚本目前仅提供 macOS arm64 与 Linux x86_64 预编译；CUDA 性能低于 llama.cpp，已列入 roadmap。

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

- 纯 Rust 实现 GGUF 推理：加载器、量化内核、注意力与专家路由自带
- OpenAI/Anthropic/Responses 兼容服务器，支持连续批处理与 KV 共享
- 支持 K-quants、IQ、MXFP4 等量化格式及 MoE 的 GPU 路由
- `frink parity` 对 libllama 做 token/logit/贪心解码比对

## 适用场景

- 在 Mac（Metal）或 NVIDIA 机器上本地运行 GGUF 模型推理
- 用 OpenAI 兼容 API 为 agent 应用提供本地模型服务
- 替代工具链做量化（quantize/imatrix）与基准测试

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **A pure-Rust GGUF inference engine. Dense and MoE, on CPU, Apple Metal, or CUDA.**
> L25: Frink loads GGUF checkpoints and runs them on the hardware you already
> L46: - **An OpenAI-compatible server**, plus the Anthropic and Responses

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 70 --> 76
    line [71, 72, 71, 72, 73, 74, 75, 75]
```

2026-11-18 71 → 2026-12-17 75（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8e5148b8a6a9` · [字段定义](../../DATASET.md)*
