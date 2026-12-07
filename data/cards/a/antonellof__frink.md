# antonellof/frink

⭐ 73 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**纯 Rust 实现的 GGUF 本地推理引擎，含 OpenAI 兼容服务**

用 Rust 从零实现的 GGUF 推理引擎，支持稠密与 MoE 模型、K-quants/IQ/MXFP4 等量化格式，可在 CPU、Apple Metal 与 CUDA 上运行。提供单二进制 CLI（download/bench/quantize 等）与 OpenAI 兼容 API 服务器，兼容 llama.cpp 的 CLI 标志与采样行为，并有 parity 对数验证；另可作为 Rust 库（frink-inference）使用。预编译包覆盖 macOS arm64 与 Linux x86_64，其他平台需 cargo 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载 GGUF 权重，支持稠密与 MoE（GPU expert 路由）
- OpenAI 兼容服务器，另支持 Anthropic 与 Responses API、连续批处理、可续流
- 结构化输出：GBNF 语法/JSON schema/tool_choice 掩码，12 种工具调用格式解析
- 无损投机解码（draft 模型/DFlash/prompt lookup）与 BGE/E5/GTE 嵌入重排

## 适用场景

- 本地 CPU/GPU 运行 GGUF 模型生成文本
- 搭建 OpenAI 兼容的本地推理服务
- 为 Rust 项目嵌入 GGUF 推理能力
- 与 llama.cpp 做同机基准对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A pure-Rust GGUF inference engine. Dense and MoE, on CPU, Apple Metal, or CUDA.**
> L46: - **An OpenAI-compatible server**, plus the Anthropic and Responses
> L144: Serve it on `127.0.0.1:8383` and point any OpenAI client at `/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 61 --> 74
    line [62, 67, 69, 70, 71, 72, 71, 72, 73, 73]
```

2026-11-07 62 → 2026-12-07 73（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `beb47e0f862b` · [字段定义](../../DATASET.md)*
