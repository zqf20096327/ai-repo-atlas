# bigsk1/voice-chat-ai

⭐ 479 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/bigsk1/voice-chat-ai) · 个人维护

**本地/云端语音对话应用：与多种 AI 角色实时语音交流**

基于 FastAPI 的语音对话应用：语音经 STT（OpenAI 或本地 Faster Whisper）转文字，由 OpenAI、xAI、Anthropic 或本地 Ollama 模型生成回复，再经 TTS（Spark-TTS、Kokoro、OpenAI、ElevenLabs、Typecast、Speechify、xAI）朗读。支持 WebRTC 实时语音、角色扮演与游戏/故事模式、情感分析调整语气。聊天与语音提供商可混搭，通过 Web UI 或 CLI 使用。本地语音克隆（Spark-TTS）为可选安装，需额外磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天提供商（OpenAI/xAI/Anthropic/Ollama）与语音提供商可自由混搭
- OpenAI Realtime 经 WebRTC 支持可打断的实时语音对话
- Spark-TTS 本地零样本语音克隆，Kokoro 本地 TTS 无需 API key
- 15+ 游戏类型与交互式故事模式

## 适用场景

- 用麦克风和多种 AI 角色进行语音对话
- 离线运行：Ollama 模型配合 Kokoro/Spark-TTS 本地语音
- 体验 AI 主持的互动游戏和故事冒险

## 场景标签

`语音 Agent` `语音合成` `语音识别` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L6: Voice Chat AI is a project that allows you to interact with different AI characters using speech. You can choose bet
> L34: - **Supports OpenAI, xAI, Anthropic or Ollama language models**: Choose the model that best fits your needs.
> L36: - **Provides speech to speech using OpenAI Realtime API**: Have a real time conversation with AI characters, interr

## 星数曲线

```mermaid
xychart-beta
    title "bigsk1/voice-chat-ai 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 473 --> 480
    line [474, 475, 474, 475, 476, 475, 476, 477, 479, 479]
```

2026-12-03 474 → 2027-01-02 479（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ef084c3a7b33` · [字段定义](../../DATASET.md)*
