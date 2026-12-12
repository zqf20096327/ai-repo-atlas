# ddalcu/mlx-serve

⭐ 2,833 · Zig · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护 · 中文 README

**Apple Silicon 本地 LLM 推理服务器，兼容 OpenAI/Anthropic API**

面向 Apple Silicon Mac 的本地推理服务器与 macOS 原生应用：运行开源模型提供聊天、代码 agent、图像/视频/音乐/语音/3D 生成与语音转写。服务器监听本地端口并同时提供 OpenAI、Anthropic 与 Ollama 三种 API，可接入 Claude Code、Codex 等 agent 工具；应用侧可按内存推荐模型，支持模型从 SSD 读取专家权重、多机协同。需 macOS 26.2+，MIT 许可，构建不依赖 Python。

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

- 单端口同时提供 OpenAI、Anthropic、Ollama API，含流式、工具调用、JSON schema、视觉与推理
- 本地启动 Claude Code/Codex 等 coding agent 并按模型真实上下文窗口配置
- 媒体生成覆盖图像、视频、音乐、TTS 语音克隆、3D 与 30 语言语音转写
- 128 GB Mac 可运行专家权重从 SSD 读取的大模型，双机 Thunderbolt 5 联合推理

## 适用场景

- 在 Mac 上离线运行本地模型替代云端 API 做日常聊天
- 让 Claude Code 等 agent 工具接入本地开源模型
- 本地批量生成图像、视频、音乐与语音
- 按内存表为不同配置的 Mac 选择合适模型

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L37: The server listens on `http://localhost:11234`. Point any OpenAI, Anthropic or Ollama client at it, or open that ad
> L54: - **The APIs your tools already use.** OpenAI chat, completions and Responses, Anthropic Messages and Ollama, all o

## 星数曲线

```mermaid
xychart-beta
    title "ddalcu/mlx-serve 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2410 --> 2858
    line [2447, 2457, 2472, 2478, 2488, 2494, 2503, 2517, 2541, 2576, 2588, 2603, 2608, 2648, 2667, 2682, 2697, 2712, 2721, 2740, 2753, 2775, 2792, 2809, 2821]
```

2026-11-13 2,447 → 2026-12-12 2,821（+374）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c4c0546a345c` · [字段定义](../../DATASET.md)*
