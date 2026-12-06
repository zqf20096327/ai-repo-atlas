# ddalcu/mlx-serve

⭐ 2,753 · Zig · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护

**为 Apple Silicon 用户提供本地 LLM 与媒体生成的推理服务器与应用**

面向 Mac 的本地推理服务器与配套桌面应用，运行开源模型实现聊天、编码 agent、图像/视频/音乐/语音/3D 生成与语音转写。单端口同时提供 OpenAI、Anthropic、Ollama 三种 API 兼容接口，可将 Claude Code 等 agent 工具指向本地模型。支持 MLX 与 GGUF 模型，128 GB Mac 可从 SSD 流式读取专家权重运行大模型，多 Mac 可经 Thunderbolt 5 或网络协同。提供 Homebrew 安装与源码构建，MIT 许可。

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

- 单端口提供 OpenAI/Anthropic/Ollama API 兼容接口，含流式、工具调用、vision
- mlx-serve launch claude 可将 Claude Code 指向本地模型
- 支持 MLX 架构模型与任意 GGUF，并按 Mac 内存推荐模型
- 图像/视频/音乐/TTS/语音识别/3D 生成等媒体端点

## 适用场景

- 在 Mac 上离线运行本地模型做聊天与编码
- 让 Claude Code/Codex 等 agent 工具接入本地模型
- 本地生成图像、视频、音乐与语音转写
- 多台 Mac 组网共享模型推理

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L37: The server listens on `http://localhost:11234`. Point any OpenAI, Anthropic or Ollama client at it, or open that ad

## 星数曲线

```mermaid
xychart-beta
    title "ddalcu/mlx-serve 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2007 --> 2820
    line [2074, 2405, 2420, 2428, 2440, 2447, 2457, 2472, 2478, 2488, 2494, 2503, 2517, 2541, 2576, 2588, 2603, 2608, 2648, 2667, 2682, 2697, 2712, 2721, 2740, 2753]
```

2026-11-06 2,074 → 2026-12-06 2,753（+679）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b2edacf07cf3` · [字段定义](../../DATASET.md)*
