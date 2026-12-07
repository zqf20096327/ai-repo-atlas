# antonellof/frink

⭐ 73 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**给本地跑 GGUF 模型的开发者提供纯 Rust 推理引擎与 OpenAI 兼容服务**

纯 Rust 编写的 GGUF 推理引擎，不绑定 llama.cpp 或封装 ggml，加载器、量化内核、注意力与专家路由均在 Rust 中实现。支持 CPU、Apple Metal 与 CUDA 后端，加载 K-quants、IQ、MXFP4 等量化格式；提供 OpenAI 兼容服务器及 Anthropic、Responses API、投机解码、MoE 专家路由、嵌入与重排序。通过 parity 测试与 llama.cpp 对齐 logits，性能对比数据在 benchmarks/RESULTS.md 附实测依据。提供预编译二进制、crates.io 安装、库形式（frink-inference）及 Web UI（Frink Studio）。声明由 AI 辅助开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Rust 实现的 GGUF 加载、量化内核与 MoE 专家路由，不绑定 llama.cpp/ggml
- OpenAI 兼容服务器，另支持 Anthropic 与 Responses API、分页 KV 共享与可恢复流
- GBNF/JSON schema/强制 tool_choice 的结构化输出约束，工具调用解析 12 种格式
- frink parity 逐 token/logit 对齐 llama.cpp，107 种架构有对比覆盖

## 适用场景

- 在 Mac/CUDA/CPU 本地运行 GGUF 模型并通过 OpenAI 客户端调用
- 为 agent 应用提供带工具调用解析与推理流的本地推理服务
- 需要 BGE/E5/GTE 嵌入与重排序的检索场景
- 与 llama.cpp 做同机同模型的基准对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A pure-Rust GGUF inference engine. Dense and MoE, on CPU, Apple Metal, or CUDA.**
> L25: Frink loads GGUF checkpoints and runs them on the hardware you already
> L46: - **An OpenAI-compatible server**, plus the Anthropic and Responses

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `339878bb2bc5` · [字段定义](../../DATASET.md)*
