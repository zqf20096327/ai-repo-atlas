# study8677/open-gpt-live

⭐ 24 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/study8677/open-gpt-live) · 个人维护 · 中文 README

**可自托管的开源实时语音 AI 会话层参考实现**

面向浏览器与 GPT 类模型基础设施之间的语音会话层，提供可自托管的参考实现：浏览器端采集音频与 VAD，经类型化 WebSocket 协议连接 Gateway，编排流式 STT、流式 LLM 回复、分句 TTS 播放与打断传播。模型通过 provider 接口替换，默认走 OpenAI 兼容 API；另有实验性 Docker profile 用 Ollama、faster-whisper 与 Kokoro 做本地推理。不含认证、计费、多租户与长期记忆，会话历史仅存于当前连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可检查、可替换的类型化 WebSocket 会话协议（packages/protocol）
- 自适应浏览器 RMS VAD 与 400 ms PCM pre-roll 首音节保护
- 每轮延迟遥测面板：首转录、首 token、首音频、噪声底与阈值
- 实验性本地 AI profile：Ollama LLM + faster-whisper STT + Kokoro TTS

## 适用场景

- 自建一套可打断、带实时字幕的语音对话管道
- 为语音会话层做二次开发时参考可检查的协议与事件流
- 在无云 API key 环境下用本地模型跑语音链路（实验性）
- 测量并调优语音链路各环节延迟

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7:  An open voice-AI session layer that can listen, speak, and be interrupted.
> L99: OpenGPT Live is a self-hostable realtime voice AI reference implementation for the session layer between browser au

## 星数曲线

```mermaid
xychart-beta
    title "study8677/open-gpt-live 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-26 22 → 2026-12-25 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d5c0146b99a0` · [字段定义](../../DATASET.md)*
