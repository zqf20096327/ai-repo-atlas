# huggingface/speech-to-speech

⭐ 14,009 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/huggingface/speech-to-speech) · 组织维护

**本地运行的低延迟开源语音助手流水线**

由开源模型组成的低延迟语音 Agent，可在本地完整运行：一条命令启动对话，无需 API key 或云服务。默认流水线为 Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS，四个阶段均为线程级级联，每个阶段可经 CLI 参数换用多种后端。服务端以 WebSocket/WebRTC 提供 OpenAI Realtime 协议，面向 OpenAI Realtime API 构建的应用可指向本地服务。提供麦克风客户端、浏览器 demo 及 Open WebUI、LiveKit 等接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 5,65 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)
- 安装:pypi 包 `speech-to-speech` 月下载 2,270
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API

## 能力要点

- 默认四级流水线（VAD/STT/LLM/TTS），每阶段多后端可换
- 服务端实现 OpenAI Realtime 协议（WebSocket/WebRTC），兼容现有 Realtime 客户端
- 一条命令本地运行，首次下载模型后可完全离线
- 可选说话人分离与口型（viseme）输出，用于头像/机器人客户端

## 适用场景

- 在自己电脑上与本地语音助手实时对话
- 把依赖 OpenAI Realtime API 的应用切换到自托管服务器
- 为 Reachy Mini 等机器人提供对话后端
- 为头像/机器人客户端生成同步口型

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11: A low-latency voice agent built from open models that **runs entirely on your computer**. One command starts a conv
> L13: The default pipeline is **Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS**, and every stage is swappable. The s

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/speech-to-speech 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13775 --> 14030
    line [13796, 13806, 13810, 13816, 13819, 13904, 13943, 13956, 13965, 13971, 13976, 13982, 13989, 13969, 13972, 13974, 13979, 13980, 13982, 13987, 13988, 13992, 13997, 13998, 14004, 14005, 14009]
```

2026-11-27 13,796 → 2026-12-26 14,009（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `43a14bc156da` · [字段定义](../../DATASET.md)*
