# ddalcu/mlx-serve

⭐ 2,974 · Zig · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护

**Mac 本地 LLM 与媒体推理服务器，兼容 OpenAI/Anthropic/Ollama API**

面向 Apple Silicon 的本地推理服务器与 macOS 应用：一个本地服务同时提供 OpenAI、Anthropic 和 Ollama 兼容 API，支持聊天、编码 agent、图像/视频/音乐/语音/3D 生成与 30 种语言的语音转写。无 Python 依赖，离线运行，MIT 许可。后端以 Zig 构建（内含 MLX 与 llama.cpp），前端为 Swift 应用；提供 Homebrew 安装、源码构建与 Linux/NVIDIA GPU 下载。要求 macOS 26.2 及以上。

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

- 单端口同时提供 OpenAI、Anthropic、Ollama 三种兼容 API，含流式与工具调用
- 本地模型对接 Claude Code、Codex、OpenCode 等编码 agent
- 支持图像/视频/音乐/TTS/语音识别/3D 等媒体生成端点
- 按 Mac 内存推荐模型；支持 SSD 流式读取专家权重与多机协作

## 适用场景

- 在 Mac 上离线运行本地模型并与编码 agent 配合使用
- 为已有 OpenAI/Anthropic/Ollama 客户端提供本地推理后端
- 在本地生成图片、视频、音乐并转写会议记录

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L64: - **The APIs your tools already use.** OpenAI chat, completions and Responses, Anthropic Messages and Ollama, all o

## 星数曲线

```mermaid
xychart-beta
    title "ddalcu/mlx-serve 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2566 --> 3011
    line [2603, 2608, 2648, 2667, 2682, 2697, 2712, 2721, 2740, 2753, 2775, 2792, 2809, 2821, 2833, 2845, 2878, 2887, 2897, 2907, 2916, 2926, 2937, 2942, 2952, 2961, 2974]
```

2026-11-26 2,603 → 2026-12-25 2,974（+371）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6ec634ab676e` · [字段定义](../../DATASET.md)*
