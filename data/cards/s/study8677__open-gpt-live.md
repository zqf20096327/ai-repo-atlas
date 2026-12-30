# study8677/open-gpt-live

⭐ 25 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/study8677/open-gpt-live) · 个人维护 · 中文 README

**自托管实时语音 AI 会话层：听、说、可打断**

一个可自托管的实时语音 AI 参考实现，连接浏览器音频与 GPT 类模型基础设施。浏览器端提供 VAD、实时转写、流式 LLM 回复与可打断的 TTS 播放，各环节通过可检视的 TypeScript WebSocket 协议连接；LLM、批量 STT、流式 STT、TTS 均置于可替换的 provider 适配接口之后。提供 pnpm 源码运行与实验性 Docker 本地 AI 档（Ollama + faster-whisper + Kokoro）。限制包括：会话历史仅存于当前连接、无认证/计费/多租户、实时 STT 适配器仅支持 OpenAI 协议、Chromium 为已验证浏览器基线。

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

- 浏览器 VAD、流式 STT、流式 LLM 回复与可打断 TTS 的完整语音回合链路
- LLM/STT/TTS 均在 provider 接口之后，可替换模型
- 逐回合延迟遥测：首转写、首 token、首音频、噪声底与阈值面板
- 实验性本地 AI 档：Ollama + Speaches/faster-whisper/Kokoro，无需 OpenAI key

## 适用场景

- 自托管搭建可打断的实时语音对话应用
- 作为语音会话层参考实现，替换自己偏好的 LLM/STT/TTS 提供方
- 无云 API key 时用本地容器跑通语音 AI 流程
- 测量并调优语音回合的首响应延迟

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7:  An open voice-AI session layer that can listen, speak, and be interrupted.
> L9:  Browser VAD, live transcripts, streamed LLM responses, and TTS playback—connected by a typed WebSocket protocol you
> L99: OpenGPT Live is a self-hostable realtime voice AI reference implementation for the session layer between browser au

## 星数曲线

```mermaid
xychart-beta
    title "study8677/open-gpt-live 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 25]
```

2026-12-01 22 → 2026-12-30 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `735e09d066a8` · [字段定义](../../DATASET.md)*
