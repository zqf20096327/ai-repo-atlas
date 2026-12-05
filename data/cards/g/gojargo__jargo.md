# gojargo/jargo

⭐ 119 · Go · BSD-2-Clause · 推送 2026-12-04 · [GitHub](https://github.com/gojargo/jargo) · [官网](https://gojargo.dev/) · 个人维护

**Go 实时语音 AI agent 框架：STT→LLM→TTS 语音管道**

jargo 是 Pipecat 的 Go 移植版，为构建实时语音 agent 提供框架：音频经 WebRTC/WebSocket/LiveKit/电话媒体流进出，内部是流式 STT→LLM→TTS 或 speech-to-speech 管道，带 Silero VAD + Smart Turn 实现轮次切换与打断（barge-in）。50+ 提供商通过小型接口接入，可替换任一 STT/LLM/TTS 而不动管道其余部分。默认构建无 cgo，面向想用静态二进制部署语音服务的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- STT→LLM→TTS 与 speech-to-speech（OpenAI Realtime、Gemini Live、AWS Nova Sonic 等）双路径
- Silero VAD + Smart Turn v3 本地 ONNX 实现轮次切换与打断，模型内嵌二进制
- 50+ STT/LLM/TTS 提供商经统一小接口可替换
- 无 cgo 构建，1,000 并发会话基准数据随附

## 适用场景

- 用 Go 构建接听电话的语音 agent（Twilio/Telnyx 等媒体流）
- 从 Pipecat 迁移现有语音机器人到 Go 部署
- 浏览器端 WebRTC 实时语音对话应用
- 需要打断与轮次切换的客服/语音助手服务端

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: **jargo** is a framework for real-time voice agents in Go: audio in over WebRTC,
> L75: - **50+ providers** behind small interfaces: swap any STT, LLM or TTS without touching the rest of the pipeline.
> L73: - **Streaming voice pipeline**: STT → LLM → TTS, with prompt caching and function calling.

## 星数曲线

```mermaid
xychart-beta
    title "gojargo/jargo 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05"]
    y-axis "stars" 102 --> 120
    line [105, 103, 109, 108, 110, 111, 112, 113, 114, 115, 116, 117, 119]
```

2026-11-02 105 → 2026-12-05 119（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `1fe41019c53e` · [字段定义](../../DATASET.md)*
