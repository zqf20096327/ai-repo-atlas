# itsthecsguy/loopy

⭐ 71 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/itsthecsguy/loopy) · 个人维护

**自托管 LLM 推理引擎，在 Apple Silicon/NVIDIA GPU 上本地运行 GGUF 模型**

用 Rust 编写的自托管 LLM 推理引擎，支持 CUDA 与 Metal 后端，在 Apple Silicon Mac 或带 NVIDIA GPU 的 Linux 机器上本地运行 GGUF 语言模型。提供终端聊天（loopy run --chat）、Web UI 聊天界面、OpenAI 与 Anthropic 兼容的 HTTP API（/v1/chat/completions），并支持连续批处理的多用户并行服务。内置模型目录经 loopy pull 下载，也可直接传入本地 GGUF 路径。Linux 运行需 NVIDIA 驱动与 CUDA Toolkit 12.8+。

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

- 支持 CUDA 与 Metal 两种 GPU 后端，运行 GGUF 模型
- 提供 OpenAI 与 Anthropic 兼容的 HTTP API 与 Web UI
- 支持连续批处理多用户并行服务（--parallel）
- 终端聊天无需启动服务器，可直接运行

## 适用场景

- 在 Apple Silicon Mac 上本地运行 GGUF 模型对话
- 用 OpenAI/Anthropic 客户端接入自托管推理服务
- 多用户并行场景下的批量推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Run GGUF language models locally on Apple Silicon Macs or Linux machines with NVIDIA GPUs. Chat in a terminal or bro
> L43: Download the archive for Apple Silicon or Linux CUDA from GitHub Releases. Extract it and put `loopy` on your `PATH

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/loopy 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 20 --> 75
    line [24, 38, 40, 41, 42, 68, 70, 71]
```

2026-12-16 24 → 2026-12-23 71（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a0b535da71b7` · [字段定义](../../DATASET.md)*
