# antonellof/frink

⭐ 80 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/frink/) · 个人维护

**给本地运行 GGUF 模型的开发者提供纯 Rust 推理引擎与 OpenAI 兼容服务**

纯 Rust 编写的 GGUF 推理引擎，支持 CPU、Apple Metal 与 CUDA 三种后端，加载器、内核、注意力与专家路由均无 C/C++ 依赖。提供命令行运行与 OpenAI/Anthropic/Responses 兼容服务器，支持 117 种架构、K-quants/IQ/MXFP4 等量化、连续批处理、前缀共享、投机解码及 download/quantize/bench/parity 等工具。命令与 flag 与 llama.cpp 一致并以其为参照做逐 logit 对比测试；README 同时公布各后端相对参照实现的实测差距。安装脚本仅覆盖 macOS arm64 与 Linux x86_64，其他平台需 Cargo 编译并选择后端特性。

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

- 纯 Rust 实现，加载器、内核、注意力与专家路由无 C/C++ 引擎
- OpenAI/Anthropic/Responses 兼容服务器，支持工具调用、JSON schema、GBNF 输出、嵌入与重排序
- 支持连续批处理、前缀共享与多种投机解码（DFlash/DSpark/EAGLE-3/MTP/n-gram）
- 附 download/quantize/imatrix/gguf-split/bench/parity 工具集与 Rust 库 frink-inference

## 适用场景

- 在本地命令行下载并运行 Hugging Face 上的 GGUF 模型
- 在本地起一个 OpenAI 兼容服务器供现有客户端调用
- 用 frink bench 在自己的机器上与参照实现做性能对比
- 在 Rust 程序中通过 frink-inference 库集成推理能力

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L21: Frink runs GGUF language models from the command line or behind an
> L32: - **Server.** OpenAI, Anthropic and Responses APIs, tool calls, JSON
> L53: With Cargo, choose the backend as a feature: `metal`, `cuda`, or none

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 70 --> 81
    line [71, 72, 73, 74, 75, 77, 78, 79, 80, 80]
```

2026-12-01 71 → 2026-12-30 80（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `25e0b53c2993` · [字段定义](../../DATASET.md)*
