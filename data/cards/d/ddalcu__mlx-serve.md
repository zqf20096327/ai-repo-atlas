# ddalcu/mlx-serve

⭐ 2,775 · Zig · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护

**为 Apple Silicon 用户提供本地 LLM 推理服务器，兼容 OpenAI/Anthropic API**

面向 Mac 的本地 LLM 与媒体服务器：一个原生应用加一个本地服务器，在同一端口提供 OpenAI、Anthropic 和 Ollama 三种 API，可离线运行，无需 Python 与账户，MIT 许可。功能覆盖本地模型聊天、配合 Claude Code 等编码代理、图像/视频/音乐/语音/3D 生成、30 语言语音转写、多 Mac 协同运行大模型。支持 MLX 架构模型与 GGUF，应用按 Mac 内存建议模型，提供 Homebrew 安装与源码构建（Zig 后端 + Swift 前端，需 Xcode）。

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

- 同一端口提供 OpenAI、Anthropic 和 Ollama API，支持流式、工具调用、JSON schema、视觉与推理
- 支持编码代理：mlx-serve launch claude 可在本地模型上运行 Claude Code、Codex、OpenCode 等
- 媒体能力：FLUX.2 图像、LTX-Video 视频、ACE-Step 音乐、Qwen3-TTS 语音克隆、Hunyuan3D
- 128 GB Mac 可从 SSD 读取专家权重运行大模型，两台 Mac 可经 Thunderbolt 5 共跑一个模型

## 适用场景

- 在 Mac 上离线运行本地模型进行聊天与编码代理工作
- 让使用 OpenAI/Anthropic API 的现有工具指向本地服务器
- 在本地生成图像、视频、音乐或克隆语音
- 在内存有限的 Mac 上选择并运行适合的模型

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L54: - **The APIs your tools already use.** OpenAI chat, completions and Responses, Anthropic Messages and Ollama, all o

## 星数曲线

```mermaid
xychart-beta
    title "ddalcu/mlx-serve 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2368 --> 2812
    line [2405, 2420, 2428, 2440, 2447, 2457, 2472, 2478, 2488, 2494, 2503, 2517, 2541, 2576, 2588, 2603, 2608, 2648, 2667, 2682, 2697, 2712, 2721, 2740, 2753, 2775, 2775]
```

2026-11-08 2,405 → 2026-12-08 2,775（+370）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7988997048a7` · [字段定义](../../DATASET.md)*
