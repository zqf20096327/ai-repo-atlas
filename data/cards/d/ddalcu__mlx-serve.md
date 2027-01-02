# ddalcu/mlx-serve

⭐ 3,071 · Zig · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护

**Apple Silicon 本地 LLM 推理服务器，兼容 OpenAI/Anthropic/Ollama API**

面向 Mac 的本地推理服务器与原生应用：以 Zig 为后端、Swift 应用为前端，无需 Python 即可离线运行开源模型。覆盖聊天、编码 agent、图像/视频/音乐生成、语音识别与 TTS。单端口同时提供 OpenAI、Anthropic、Ollama 三种 API，支持流式、工具调用、JSON schema、视觉与推理。按内存档位推荐模型，支持从 SSD 流式读取专家权重跑超显存模型，也可从源码构建（需 Xcode）。MIT 许可。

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

- 单端口提供 OpenAI、Anthropic、Ollama 三种兼容 API
- 图像/视频/音乐/语音/3D 媒体生成与转录能力
- 按内存推荐模型，支持 SSD 流式读取专家权重与多机协同
- 提供 brew 安装与源码构建（Zig/MLX/llama.cpp）

## 适用场景

- 在 Mac 上离线运行本地模型并通过标准 API 接入现有工具
- 让 Claude Code、Codex 等编码 agent 使用本地模型
- 本地生成图像、视频、音乐与语音转录

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L47: The server listens on `http://localhost:11234`. Point any OpenAI, Anthropic or Ollama client at it, or open that ad
> L64: - **The APIs your tools already use.** OpenAI chat, completions and Responses, Anthropic Messages and Ollama, all o

## 星数曲线

```mermaid
xychart-beta
    title "ddalcu/mlx-serve 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2686 --> 3106
    line [2721, 2740, 2753, 2775, 2792, 2809, 2821, 2833, 2845, 2878, 2887, 2897, 2907, 2916, 2926, 2937, 2942, 2952, 2961, 2974, 2984, 2998, 3021, 3041, 3064, 3071, 3071]
```

2026-12-04 2,721 → 2027-01-02 3,071（+350）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `59ff25d33a25` · [字段定义](../../DATASET.md)*
