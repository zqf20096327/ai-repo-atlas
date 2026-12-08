# ddalcu/mlx-serve

⭐ 2,792 · Zig · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护

**macOS 本地 LLM 与媒体推理服务器，兼容 OpenAI/Anthropic/Ollama API**

面向 Apple Silicon 的本地推理服务器与 macOS 应用：通过 MLX 与 llama.cpp 运行开放模型，提供聊天、图像、视频、音乐、语音与 3D 生成，单端口同时暴露 OpenAI、Anthropic 与 Ollama 三种 API。提供桌面应用、CLI 与 Homebrew 安装，无需 Python、可离线运行、MIT 许可；应用按 Mac 内存推荐模型，支持把专家权重从 SSD 流式读取以运行更大模型，iPhone 版需 A17 Pro 及以上。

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

- 单端口同时提供 OpenAI、Anthropic Messages 与 Ollama API，含流式、工具调用与 JSON schema
- 支持图像/视频/音乐/语音（30 种语言转写）/3D 生成等媒体端点
- 本地模型驱动编码代理：可启动 Claude Code、Codex 等
- 按 Mac 内存分档推荐模型，支持 SSD 流式读取专家权重与多机协作

## 适用场景

- 在 Mac 上离线运行开放模型并通过 OpenAI 兼容 API 接入现有工具
- 让 Claude Code/Codex 等编码代理使用本地模型
- 在本地生成图片、视频、音乐并做会议转写
- 在 128 GB Mac 上运行超出内存的大模型

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L37: The server listens on `http://localhost:11234`. Point any OpenAI, Anthropic or Ollama client at it, or open that ad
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `794b34205b00` · [字段定义](../../DATASET.md)*
