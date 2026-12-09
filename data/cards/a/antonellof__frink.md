# antonellof/frink

⭐ 73 · Rust · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/antonellof/frink) · [官网](https://www.fratepietro.com/2026/frink-rust-alternative-to-llama-cpp/) · 个人维护

**纯 Rust 实现的 GGUF 本地推理引擎，含 OpenAI 兼容服务器**

以 Rust 从头实现 GGUF 加载、量化内核、注意力与专家路由，不绑定或封装 llama.cpp/ggml；提供单二进制 CLI（download/bench/quantize/imatrix 等）与兼容 OpenAI、Anthropic、Responses API 的服务器，支持连续批处理、投机解码、MoE GPU 路由、嵌入与重排序。提供 macOS arm64 与 Linux x86_64 预编译包、crates.io 安装与 Docker 镜像。README 公布与 llama.cpp 的逐项性能对比数据，CUDA 路径在部分模型上慢于对手并列为路线图事项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现 GGUF 推理，支持 CPU、Apple Metal、CUDA 及早期 Vulkan 后端
- OpenAI/Anthropic/Responses API 兼容服务器，支持分页 KV 共享、模型热切换与可恢复流
- GBNF/JSON schema 结构化输出与 12 种工具调用格式解析
- frink parity 对照 libllama 做逐 token/logit 数值校验，覆盖 107 种架构

## 适用场景

- 在本地 Mac/Linux 硬件上运行 GGUF 模型推理
- 用兼容 OpenAI 的本地服务器替代远端 API 接入客户端
- 作为 Rust 库（frink-inference）在应用中嵌入 GGUF 解码能力
- 对同一 GGUF 文件做与 llama.cpp 的数值一致性与性能对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A pure-Rust GGUF inference engine. Dense and MoE, on CPU, Apple Metal, or CUDA.**
> L25: Frink loads GGUF checkpoints and runs them on the hardware you already
> L46: - **An OpenAI-compatible server**, plus the Anthropic and Responses

## 星数曲线

```mermaid
xychart-beta
    title "antonellof/frink 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-09"]
    y-axis "stars" 68 --> 74
    line [69, 70, 71, 72, 71, 72, 73, 73]
```

2026-11-10 69 → 2026-12-09 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `8bfafc72679a` · [字段定义](../../DATASET.md)*
