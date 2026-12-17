# huggingface/speech-to-speech

⭐ 13,980 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/huggingface/speech-to-speech) · 组织维护

**面向开发者的本地全开源语音 agent 管线与 Realtime 服务器**

用开源模型搭建低延迟语音对话 agent：默认管线为 Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS，四个阶段各有多个可互换后端，通过 CLI 标志选择。服务器以 WebSocket/WebRTC 提供 OpenAI Realtime 协议，面向 OpenAI Realtime API 的客户端可改为指向本地服务器；README 称该管线在生产中作为 Reachy Mini 机器人的对话后端。首次运行下载模型后可完全离线工作，无需 API key。macOS 需 16GB 统一内存，NVIDIA Linux/Windows 需 24GB VRAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 5,65 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)
- 安装:pypi 包 `speech-to-speech` 月下载 2,270
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API

## 能力要点

- 单命令启动本地语音对话，无需 API key 与云服务
- VAD/STT/LLM/TTS 四阶段后端均可通过 CLI 标志互换（支持表中列出 30+ 后端）
- 服务器实现 OpenAI Realtime 协议，兼容 OpenAI Agents SDK 与 LiveKit Agents
- 可选语音转 viseme 输出与流式说话人分离（diarization）

## 适用场景

- 在自己的电脑上与本地模型进行语音对话
- 把面向 OpenAI Realtime API 的应用切换到自托管服务器
- 为机器人或虚拟形象客户端搭建语音交互后端
- 按平台与硬件选择组合不同 STT/LLM/TTS 后端

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L11: A low-latency voice agent built from open models that **runs entirely on your computer**. One command starts a conv
> L13: The default pipeline is **Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS**, and every stage is swappable. The s
> L94: - LiveKit Agents, as the agent's realtime model

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/speech-to-speech 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 13679 --> 14017
    line [13707, 13737, 13753, 13758, 13763, 13767, 13776, 13788, 13796, 13806, 13810, 13816, 13819, 13904, 13943, 13956, 13965, 13971, 13976, 13982, 13989, 13969, 13972, 13974, 13979, 13980]
```

2026-11-18 13,707 → 2026-12-17 13,980（+273）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 low · 依据 README sha `d2a3fd33aa37` · [字段定义](../../DATASET.md)*
