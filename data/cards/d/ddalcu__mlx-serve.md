# ddalcu/mlx-serve

⭐ 2,897 · Zig · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护

**Apple Silicon 本地 LLM 与媒体推理服务器，兼容 OpenAI/Anthropic API**

面向 Apple Silicon Mac 的本地推理服务器与配套 macOS 应用：运行开源模型提供聊天、编程 agent、图像/视频/音乐/语音/3D 生成及 30 种语言语音转写；单端口同时提供 OpenAI、Anthropic 和 Ollama 三种 API，支持流式输出、工具调用、视觉与推理，可离线运行且不依赖 Python。后端用 Zig 构建（含 MLX 与 llama.cpp），提供 brew/下载包安装与源码构建，另有 iPhone 版需 A17 Pro 及以上机型。模型加载建议按 Mac 内存分档给出。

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

- 单端口兼容 OpenAI、Anthropic、Ollama 三种 API，支持流式/工具调用/JSON schema/视觉
- mlx-serve launch claude 将本地模型接入 Claude Code 等 agent，按模型真实上下文窗口配置
- 支持媒体生成：图像（FLUX.2/Qwen-Image 等）、视频、音乐、TTS 声音克隆、语音转写、Hunyuan3D
- 128 GB Mac 通过 SSD 读取专家权重运行大模型，两台 Mac 可经 Thunderbolt 5 合跑一个模型

## 适用场景

- 在 Mac 上离线运行本地模型并与本地文档对话
- 让 Claude Code/Codex 等 agent 使用本地模型写代码
- 给已有 OpenAI/Anthropic 客户端指向本地服务器

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L40: The server listens on `http://localhost:11234`. Point any OpenAI, Anthropic or Ollama client at it, or open that ad
> L57: - **The APIs your tools already use.** OpenAI chat, completions and Responses, Anthropic Messages and Ollama, all o

## 星数曲线

```mermaid
xychart-beta
    title "ddalcu/mlx-serve 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2448 --> 2937
    line [2488, 2494, 2503, 2517, 2541, 2576, 2588, 2603, 2608, 2648, 2667, 2682, 2697, 2712, 2721, 2740, 2753, 2775, 2792, 2809, 2821, 2833, 2845, 2878, 2887, 2897]
```

2026-11-18 2,488 → 2026-12-17 2,897（+409）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b561b1e35a84` · [字段定义](../../DATASET.md)*
