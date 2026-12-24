# itsthecsguy/loopy

⭐ 74 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/itsthecsguy/loopy) · 个人维护

**在 Apple Silicon 和 NVIDIA GPU 上本地运行 GGUF 模型的推理引擎**

用 Rust 编写的自托管 LLM 推理引擎，支持 Metal（Apple Silicon）与 CUDA（Linux + NVIDIA GPU）后端，读取 GGUF 格式模型。提供终端聊天（loopy run）与服务器模式（loopy serve，带 Web UI），暴露 OpenAI 和 Anthropic 兼容的 HTTP API，内置若干模型的快捷下载名，并支持直接传入本地 GGUF 路径。安装方式为 GitHub Releases 压缩包或从源码 cargo build；源码编译需 Rust 1.88+，Linux 需 NVIDIA 驱动与 CUDA Toolkit 12.8+。README 内含与 llama.cpp、Ollama 的吞吐对比基准及逐项脚注说明。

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

- Metal 与 CUDA 双后端，运行 GGUF 模型
- 内置 OpenAI 与 Anthropic 兼容 API 端点
- 支持 DFlash/MTP 等 drafter 加速路径与连续批处理（loopy serve --parallel）
- 提供终端聊天、Web UI 与 loopy bench 基准工具

## 适用场景

- 在 Apple Silicon Mac 或 NVIDIA GPU 机器上本地运行 GGUF 模型
- 将本地模型接入 OpenAI/Anthropic 兼容客户端
- 对同一 GGUF 文件在不同运行时间做吞吐基准对比

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Run GGUF language models locally on Apple Silicon Macs or Linux machines with NVIDIA GPUs. Chat in a terminal or bro
> L47: Install Rust 1.88 or newer. On Apple Silicon, install Xcode Command Line Tools. On Linux, install the NVIDIA driver

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/loopy 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19 --> 79
    line [24, 38, 40, 41, 42, 68, 70, 71, 74]
```

2026-12-16 24 → 2026-12-24 74（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `07a396fcb07f` · [字段定义](../../DATASET.md)*
