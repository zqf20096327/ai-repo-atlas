# itsthecsguy/loopy

⭐ 81 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/itsthecsguy/loopy) · 个人维护

**本地运行 GGUF 模型的 Rust 推理引擎，支持 Metal 与 CUDA**

以 Rust 编写的本地 LLM 推理引擎，在 Apple Silicon（Metal）或 NVIDIA GPU（CUDA）的 Linux 机器上读取 GGUF 模型，提供终端聊天、Web UI 与 HTTP API（兼容 OpenAI 与 Anthropic 客户端 Base URL）。支持从 Hugging Face 拉取内置命名的模型或直接传入本地 GGUF 路径，含连续批处理并行推理。基准章节列出与 llama.cpp、Ollama 在相同模型文件与机器上的吞吐对比及复现细节。提供 Releases 预编译压缩包，也可用 cargo 从源码构建（需 Rust 1.88+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Metal 与 CUDA 后端本地运行 GGUF 模型
- 提供 OpenAI 与 Anthropic 兼容的 HTTP API Base URL
- 支持多用户连续批处理（--parallel B）
- BENCHMARKS.md 提供逐 prompt 数据与贪心一致性校验

## 适用场景

- 在 Apple Silicon Mac 或 NVIDIA GPU 机器上本地对话运行 GGUF 模型
- 为 OpenAI/Anthropic 客户端提供本地 API 端点
- 对同一模型文件在不同推理引擎间做吞吐对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Run GGUF language models locally on Apple Silicon Macs or Linux machines with NVIDIA GPUs. Chat in a terminal or bro
> L90: ## Call the API
> L95: curl http://127.0.0.1:8080/v1/chat/completions \

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/loopy 星数(近 15 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 86
    line [24, 38, 40, 41, 42, 68, 70, 71, 74, 76, 77, 79, 80, 81, 81]
```

2026-12-16 24 → 2027-01-02 81（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1b275ff1f00f` · [字段定义](../../DATASET.md)*
