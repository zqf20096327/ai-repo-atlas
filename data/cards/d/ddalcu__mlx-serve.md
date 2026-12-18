# ddalcu/mlx-serve

⭐ 2,916 · Zig · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护

**给 Mac 用户的本地 LLM 推理服务器，兼容 OpenAI/Anthropic/Ollama API**

面向 Apple Silicon 的原生推理服务器与 macOS 应用：无 Python、离线运行、MIT 许可。核心机制是在一个端口上同时提供 OpenAI、Anthropic Messages 和 Ollama 三种 API（含流式、工具调用、JSON schema、视觉与推理输出）；应用按 Mac 内存推荐模型，支持 MLX 与 GGUF 格式模型。附带媒体生成（图像/视频/音乐/语音/3D）、30 语言语音转写、大模型 SSD 专家流式读取，以及面向 iPhone 与 NVIDIA GPU 的 Linux 构建。Zig 后端，Swift 前端，需 Xcode 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单端口兼容 OpenAI/Anthropic/Ollama 三种 API，支持流式、工具调用与视觉
- 按 Mac 内存推荐模型，支持任意 MLX 模型与 GGUF 格式
- 本地运行 Claude Code 等 coding agent，设置模型真实上下文窗口
- 128 GB Mac 通过 SSD 专家流式运行更大模型，两台 Mac 可协同运行一个模型

## 适用场景

- 在 Mac 上离线运行本地模型替代云端 API
- 给 Claude Code、Codex 等本地 coding agent 提供模型后端
- 本地生成图像、视频、音乐与语音转写
- 在多台 Mac 间共享网络内模型服务

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L47: The server listens on `http://localhost:11234`. Point any OpenAI, Anthropic or Ollama client at it, or open that ad
> L64: - **The APIs your tools already use.** OpenAI chat, completions and Responses, Anthropic Messages and Ollama, all o

## 星数曲线

```mermaid
xychart-beta
    title "ddalcu/mlx-serve 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2453 --> 2948
    line [2494, 2503, 2517, 2541, 2576, 2588, 2603, 2608, 2648, 2667, 2682, 2697, 2712, 2721, 2740, 2753, 2775, 2792, 2809, 2821, 2833, 2845, 2878, 2887, 2897, 2907]
```

2026-11-19 2,494 → 2026-12-18 2,907（+413）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3adceb646376` · [字段定义](../../DATASET.md)*
