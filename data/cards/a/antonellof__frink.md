# antonellof/frink

⭐ 75 · Rust · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**给本地运行 LLM 的开发者提供纯 Rust 的 GGUF 推理引擎与 OpenAI 兼容服务器**

以 Rust 编写的 GGUF 推理引擎：自行实现加载器、量化内核、注意力与专家路由，不链接 GGML。支持 CPU、Apple Metal 与 CUDA 后端，Dense 与 MoE 模型，提供 llama.cpp 风格的 CLI、OpenAI/Anthropic/Responses 兼容服务器、结构化输出、投机解码、嵌入与重排序，附 Web UI Studio。基准数据公开于 benchmarks/RESULTS.md，其中自述 CUDA 与 CPU 路径相对 llama.cpp 存在差距（L74-81）。提供脚本安装、crates.io、Docker 镜像与 Rust 库用法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现 GGUF 加载、K-quants/IQ/MXFP4 量化内核与 MoE 专家路由
- OpenAI/Anthropic/Responses 兼容服务器，支持连续批处理、KV 共享与可恢复流
- GBNF/JSON schema/forced tool_choice 的结构化输出约束与 12 种 tool call 格式解析
- frink parity 对 libllama 做逐 token/logit 数值对齐校验，CI 覆盖 115 种架构

## 适用场景

- 在本地 CPU/Metal/CUDA 硬件上以单二进制运行 GGUF 模型推理
- 为 Agent 应用提供兼容 OpenAI API 的本地推理端点
- 需要结构化输出与工具调用解析的本地 LLM 服务部署
- 以 Rust 库形式将 GGUF 推理嵌入自有程序

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A pure-Rust GGUF inference engine. Dense and MoE, on CPU, Apple Metal, or CUDA.**
> L26: own. It does not bind to llama.cpp or wrap ggml: the loader, the
> L46: - **An OpenAI-compatible server**, plus the Anthropic and Responses

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 70 --> 76
    line [72, 71, 72, 73, 74, 75, 75]
```

2026-11-20 72 → 2026-12-19 75（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e2e4b029f847` · [字段定义](../../DATASET.md)*
