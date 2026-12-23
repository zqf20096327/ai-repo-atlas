# gojargo/jargo

⭐ 154 · Go · BSD-2-Clause · 推送 2026-12-22 · [GitHub](https://github.com/gojargo/jargo) · [官网](https://gojargo.dev/) · 个人维护

**Go 实时语音 AI agent 框架：WebRTC/电话接入，STT→LLM→TTS**

Pipecat 的 Go 移植：通过 WebRTC（Pion）、WebSocket、LiveKit 与多家电话媒体流接入音频，运行流式 STT→LLM→TTS 或单模型 speech-to-speech 管线，内嵌 Silero VAD 与 Smart Turn v3（本地 ONNX）实现 turn-taking 与 barge-in。50+ 供应商按小接口可替换，支持 MCP 工具调用、多 worker（内存/Redis/Postgres 总线）、OpenTelemetry 观测与 eval 工具。纯 Go 编译为单个静态二进制，无 cgo；ONNX Runtime 可选，缺失时仍可运行但无 barge-in。API 尚在变动中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- STT→LLM→TTS 流式管线与 speech-to-speech（OpenAI Realtime、Gemini Live、AWS Nova Sonic、xAI Realtime、Rime Prism）
- Silero VAD + Smart Turn v3 本地 ONNX，实现 turn-taking 与 barge-in，模型内嵌于二进制
- 50+ STT/LLM/TTS 供应商按小接口可替换，支持 MCP 工具与函数调用
- 纯 Go 无 cgo，单静态二进制部署；提供 distroless Docker 镜像

## 适用场景

- 用 Go 构建电话客服/语音助手 agent，接 Twilio 等电话媒体流
- 浏览器端实时语音对话（WebRTC + RTVI 客户端）
- 自选 STT/LLM/TTS 供应商组合搭建语音管线
- 从 Python/Pipecat 迁移语音服务到 Go 单二进制部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: **jargo** is a framework for real-time voice agents in Go: audio in over WebRTC,
> L70: - **Transports**: WebRTC (Pion), WebSocket (server and client), LiveKit, WhatsApp Business calls, and local audio.
> L75: - **50+ providers** behind small interfaces: swap any STT, LLM or TTS without touching the rest of the pipeline.

## 星数曲线

```mermaid
xychart-beta
    title "gojargo/jargo 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 108 --> 158
    line [112, 113, 114, 115, 116, 117, 119, 123, 124, 132, 140, 145, 148, 151, 153, 154, 154]
```

2026-11-24 112 → 2026-12-23 154（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `183bdf54c34a` · [字段定义](../../DATASET.md)*
