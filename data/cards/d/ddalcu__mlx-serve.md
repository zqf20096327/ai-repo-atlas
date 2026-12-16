# ddalcu/mlx-serve

⭐ 2,887 · Zig · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护 · 中文 README

**Mac 本地运行开源模型的推理服务器，兼容 OpenAI/Anthropic API**

面向 Apple Silicon 的本地推理服务器与 macOS 应用，无需 Python、可离线运行、MIT 许可。通过一个端口同时提供 OpenAI、Anthropic 与 Ollama 三种 API，支持聊天、代码 agent、图像/视频/音乐/语音生成与转录，支持 MLX 与 GGUF 模型，可按 Mac 内存推荐模型，支持 SSD 流式读取超大模型与多机协作。App 需 macOS 26.2+，另提供 Homebrew、Linux（NVIDIA GPU）与源码构建。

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

- 单端口同时提供 OpenAI、Anthropic、Ollama 兼容 API，支持流式、工具调用与 JSON schema
- 支持 MLX 模型与任意 GGUF，按 Mac 内存推荐可运行模型
- 媒体能力覆盖图像、视频、音乐、语音生成与 30 种语言转录
- 128 GB Mac 可从 SSD 流式读取 GLM/DeepSeek 大模型专家权重

## 适用场景

- 在 Mac 上离线运行本地模型并接入现有 OpenAI 兼容工具
- 让 Claude Code/Codex 等编码 agent 使用本地模型
- 本地生成图像、视频、音乐与语音转录
- 在多台 Mac 之间共享模型推理

## 场景标签

`推理引擎` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L40: The server listens on `http://localhost:11234`. Point any OpenAI, Anthropic or Ollama client at it, or open that ad
> L57: - **The APIs your tools already use.** OpenAI chat, completions and Responses, Anthropic Messages and Ollama, all o

## 星数曲线

```mermaid
xychart-beta
    title "ddalcu/mlx-serve 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2438 --> 2927
    line [2478, 2488, 2494, 2503, 2517, 2541, 2576, 2588, 2603, 2608, 2648, 2667, 2682, 2697, 2712, 2721, 2740, 2753, 2775, 2792, 2809, 2821, 2833, 2845, 2878, 2887]
```

2026-11-17 2,478 → 2026-12-16 2,887（+409）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `00dbee5aa5ef` · [字段定义](../../DATASET.md)*
