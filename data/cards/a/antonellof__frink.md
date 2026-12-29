# antonellof/frink

⭐ 80 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**纯 Rust 实现的 GGUF 推理引擎，支持 CPU/Metal/CUDA 与 OpenAI 兼容服务**

用 Rust 从加载器、量化内核到注意力与专家路由完整实现的 GGUF 推理引擎，无底层 C/C++ 引擎，支持 117 种模型架构（稠密与 MoE）。提供 CLI 与 OpenAI/Anthropic/Responses 兼容服务器，含工具调用、JSON schema、GBNF、嵌入、重排序与图像输入；支持连续批处理、前缀共享与投机解码，并附 download/quantize/imatrix/bench/parity 等工具。命令与参数与 llama.cpp 保持一致并以其为参照测试；性能基准表显示各后端与 llama.cpp 的速度对比结果。另以 frink-inference crate 暴露给 Rust 程序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 117 种 GGUF 架构，含稠密与 MoE，逐架构与参照实现做 logit 对比
- OpenAI/Anthropic/Responses 兼容服务器，支持工具调用、JSON schema、GBNF、嵌入、重排序与图像输入
- K-quants、IQ、MXFP4、F16/BF16 量化，权重内存映射且保持量化状态
- 提供 frink-inference Rust 库供程序嵌入

## 适用场景

- 在本地 CPU 或 Apple 芯片上运行 GGUF 格式大模型
- 用兼容 OpenAI 的本地服务替代托管 API 做推理
- 对模型做量化、imatrix 与基准测试
- 在 Rust 程序中直接嵌入推理引擎

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **A GGUF inference engine in pure Rust, for CPU, Apple Metal and CUDA.**
> L21: Frink runs GGUF language models from the command line or behind an
> L32: - **Server.** OpenAI, Anthropic and Responses APIs, tool calls, JSON

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 70 --> 81
    line [71, 72, 73, 74, 75, 77, 78, 79, 80, 80]
```

2026-11-30 71 → 2026-12-29 80（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bcb8e6946f0b` · [字段定义](../../DATASET.md)*
