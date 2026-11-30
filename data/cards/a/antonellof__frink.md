# antonellof/frink

⭐ 71 · Rust · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**纯 Rust 实现的 GGUF 本地推理引擎，含 OpenAI 兼容服务器**

以 Rust 编写的 GGUF 推理引擎，不绑定 llama.cpp 或包装 ggml，加载器、量化内核、注意力与专家路由均为自主实现；支持稠密与 MoE 模型，后端覆盖 CPU、Apple Metal 与 CUDA。提供 CLI（download、bench、quantize、imatrix 等）与 OpenAI 兼容服务器，另含 Anthropic 与 Responses API、结构化输出、投机解码、嵌入与重排序。macOS arm64 与 Linux x86_64 提供预编译二进制，性能章节自报与 llama.cpp 的对测差距。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现加载器、量化内核与专家路由，单一二进制无 Python
- OpenAI 兼容服务器，另支持 Anthropic 与 Responses API，分页 KV、连续批处理
- GBNF/JSON schema 结构化输出，工具调用解析 11 种格式
- 嵌入、重排序与打分支持 BGE、E5、GTE 及 cross-encoder

## 适用场景

- 在本地 CPU/Metal/CUDA 硬件上运行 GGUF 模型推理
- 将现有 OpenAI 客户端指向本地 /v1 端点
- 对同一 GGUF 文件与 llama.cpp 做数值对齐与性能对比
- 作为 Rust 库（frink-inference）嵌入应用

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **A pure-Rust GGUF inference engine. Dense and MoE, on CPU, Apple Metal, or CUDA.**
> L25: Frink loads GGUF checkpoints and runs them on the hardware you already
> L45: - **An OpenAI-compatible server**, plus the Anthropic and Responses

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-26", "2026-11-30"]
    y-axis "stars" 61 --> 73
    line [62, 63, 64, 62, 67, 69, 70, 71, 72, 71, 71]
```

2026-10-28 62 → 2026-11-30 71（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `dd07efa2477a` · [字段定义](../../DATASET.md)*
