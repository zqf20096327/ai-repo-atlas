# ddalcu/mlx-serve

⭐ 2,682 · Zig · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护 · 中文 README

**给 Mac 用户的本地 LLM 推理服务器与媒体生成应用**

面向 Apple Silicon 的本地推理服务器与 macOS 应用，提供聊天、编码 agent 接入、图像/视频/音乐/语音/3D 生成，以及 30 种语言语音转写与会议纪要。服务器监听本地端口，兼容 OpenAI、Anthropic 与 Ollama API，支持流式输出、工具调用、JSON schema、视觉与推理。提供应用下载、Homebrew 与源码构建安装；需要 macOS 26.2+（Apple Silicon），iPhone 版要求 A17 Pro 及以上；支持 SSD 流式读取专家权重运行超内存模型。MIT 许可。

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

- 一个端口同时兼容 OpenAI、Anthropic 与 Ollama API
- 无需 Python，Zig 后端 + Swift 前端 macOS 应用
- 支持本地编码 agent 接入（Claude Code、Codex、OpenCode 等）
- 任意 MLX 架构模型与 GGUF 均可运行

## 适用场景

- 在 Mac 上离线运行本地模型聊天与编码 agent
- 本地生成图像、视频、音乐和语音转写
- 为 OpenAI/Anthropic/Ollama 客户端提供本地 API 端点
- 在 128 GB Mac 上运行超内存的大模型

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: Run open models on your Mac: chat, coding agents, images, video, music, speech and 3D. One native app and one local 
> L37: The server listens on `http://localhost:11234`. Point any OpenAI, Anthropic or Ollama client at it, or open that ad

## 星数曲线

```mermaid
xychart-beta
    title "ddalcu/mlx-serve 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 2014 --> 2742
    line [2113, 2131, 2159, 2180, 2199, 2263, 2074, 2405, 2420, 2428, 2440, 2447, 2457, 2472, 2478, 2488, 2494, 2503, 2517, 2541, 2576, 2588, 2603, 2608, 2648, 2667, 2682]
```

2026-10-28 2,113 → 2026-11-30 2,682（+569）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e24e7c9e72ea` · [字段定义](../../DATASET.md)*
