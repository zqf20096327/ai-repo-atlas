# bigsk1/voice-chat-ai

⭐ 475 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/bigsk1/voice-chat-ai) · 个人维护

**本地语音对话应用：与多角色 AI 用语音聊天**

基于 Python/FastAPI 的语音对话应用，支持多 AI 角色选择与 Web UI 或终端交互。聊天模型支持 OpenAI、Anthropic、xAI、Ollama；语音合成支持 Spark-TTS（本地零样本克隆）、Kokoro、Qwen3 TTS、OpenAI、ElevenLabs、Typecast、Speechify、xAI；转写默认 OpenAI，可选本地 Faster Whisper。提供 OpenAI WebRTC 实时对话，含情感分析调整回复、15+ 游戏与故事模式。Docker 可运行，但实时语音交互推荐原生安装以直接访问麦克风与音频。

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

- 聊天与 TTS 均支持多供应商混合搭配（如 ElevenLabs 语音配 Ollama 模型）
- Spark-TTS 本地零样本语音克隆，可选 CPU 或 CUDA
- OpenAI WebRTC 实时对话，可打断并获得即时响应
- 15+ 游戏类型与交互式故事模式

## 适用场景

- 本地部署一个可与 AI 角色语音对话的自托管应用
- 用 Ollama 等本地模型搭配云端/本地 TTS 混合使用
- 通过语音玩互动游戏或沉浸式故事冒险

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6: Voice Chat AI is a project that allows you to interact with different AI characters using speech. You can choose bet
> L8: You can run all locally, you can use openai for chat and voice, you can mix between the two. You can use ElevenLabs 
> L34: - **Supports OpenAI, xAI, Anthropic or Ollama language models**: Choose the model that best fits your needs.

## 星数曲线

```mermaid
xychart-beta
    title "bigsk1/voice-chat-ai 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-26", "2026-11-30", "2026-12-09", "2026-12-12"]
    y-axis "stars" 469 --> 476
    line [470, 471, 472, 474, 475, 475]
```

2026-11-13 470 → 2026-12-12 475（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8839a43a2f51` · [字段定义](../../DATASET.md)*
