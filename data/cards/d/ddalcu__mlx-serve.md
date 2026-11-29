# ddalcu/mlx-serve

⭐ 2,667 · Zig · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/ddalcu/mlx-serve) · [官网](https://mlxserve.com/) · 个人维护

**Apple Silicon 上的本地推理服务器与应用：兼容 OpenAI/Anthropic/Ollama API**

面向 Mac 用户与开发者的本地 LLM 与媒体服务器：以 Zig 为后端、Swift 为前端的 macOS 原生应用，提供聊天、图像/视频/音乐/语音/3D 生成、30 种语言的语音转写；服务器在单一端口上提供 OpenAI、Anthropic Messages 与 Ollama 兼容 API，支持流式、工具调用与 JSON schema，可对接 Claude Code、Codex 等编码 agent。按 Mac 内存推荐模型，128 GB 可从 SSD 读取专家权重运行大模型。需 macOS 26.2+ 或 Apple Silicon；构建需 Xcode，无 Python。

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

- 单端口兼容 OpenAI、Anthropic、Ollama 三种 API，含流式与工具调用
- 除 LLM 外支持图像/视频/音乐/语音/3D 生成与 30 语言语音转写
- 按 Mac 内存推荐模型，支持 SSD 读取专家权重与多机协同
- MIT 许可，无需 Python、无需账户、可离线运行

## 适用场景

- 在 Mac 上离线运行本地模型进行聊天与编程
- 给 Claude Code、Codex 等编码 agent 指向本地模型
- 在局域网内为多设备提供 OpenAI 兼容推理端点
- 本地生成图片、视频、音乐并做会议转写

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
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 2015 --> 2726
    line [2104, 2113, 2131, 2159, 2180, 2199, 2263, 2074, 2405, 2420, 2428, 2440, 2447, 2457, 2472, 2478, 2488, 2494, 2503, 2517, 2541, 2576, 2588, 2603, 2608, 2648, 2667]
```

2026-10-27 2,104 → 2026-11-29 2,667（+563）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `eb174be030a9` · [字段定义](../../DATASET.md)*
