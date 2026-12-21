# itsthecsguy/loopy

⭐ 68 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/itsthecsguy/loopy) · 个人维护

**面向本地 GPU/Metal 的自托管 LLM 推理引擎**

用 Rust 编写的自托管 LLM 推理引擎，支持在 Apple Silicon（Metal）与 NVIDIA GPU（CUDA）上运行 GGUF 格式模型。提供终端聊天、Web UI 与 HTTP API 三种使用方式，兼容 OpenAI 与 Anthropic 客户端接入。安装方式包括 GitHub Releases 预编译包与 cargo 源码构建（需 Rust 1.88+）。README 给出与 llama.cpp 和 Ollama 在相同模型文件与机器上的吞吐对比表，部分行显示比值高于 1.00x，部分行（如 Gemma 4 prefill）低于 1.00x。模型权重有独立许可条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Metal（Apple Silicon）与 CUDA（NVIDIA GPU）双后端运行 GGUF 模型
- 提供终端聊天、Web UI 和 HTTP API，兼容 OpenAI/Anthropic 客户端
- 支持从 Hugging Face 拉取模型（loopy pull）及直接传入本地 GGUF 路径
- README 附带与 llama.cpp、Ollama 的同机同模型吞吐对比数据

## 适用场景

- 在本地终端直接与 GGUF 模型对话
- 自托管推理服务并通过 API 接入现有客户端
- 在 Apple Silicon 或 NVIDIA GPU 上本地运行内置命名的开源模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Run GGUF language models locally on Apple Silicon Macs or Linux machines with NVIDIA GPUs. Chat in a terminal or bro
> L42: Install Rust 1.88 or newer. On Apple Silicon, install Xcode Command Line Tools. On Linux, install the NVIDIA driver
> L47: cargo build --release --locked -p loopy-cli

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/loopy 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 20 --> 72
    line [24, 38, 40, 41, 42, 68]
```

2026-12-16 24 → 2026-12-21 68（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `aaf23f9b52d2` · [字段定义](../../DATASET.md)*
