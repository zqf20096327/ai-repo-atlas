# gojargo/jargo

⭐ 151 · Go · BSD-2-Clause · 推送 2026-12-15 · [GitHub](https://github.com/gojargo/jargo) · [官网](https://gojargo.dev/) · 个人维护

**给 Go 开发者的实时语音 AI Agent 框架（Pipecat 的 Go 移植）**

jargo 是用 Go 构建实时语音 Agent 的框架：音频经 WebRTC/WebSocket/电话/LiveKit 输入，经流式 STT→LLM→TTS 或语音到语音模型处理，支持轮次检测（Silero VAD + Smart Turn，本地 ONNX 内嵌）与打断（barge-in）。宣称 Pipecat 的 Go 移植，保留其 frames/processors/pipeline 模型与 RTVI 协议兼容。纯 Go 无 cgo，运行时 ONNX Runtime 可选（缺失时无 barge-in）。提供 go get 安装、Docker 部署镜像与大量示例。API 仍在变动中。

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

- 50+ STT/LLM/TTS 供应商经小接口可互换
- 轮次检测与打断：Silero VAD + Smart Turn v3 内嵌于二进制
- 纯 Go 无 cgo，单一静态二进制部署
- 多 worker 可经内存/Redis/Postgres 总线互联，含 OpenTelemetry 追踪与 eval 工具

## 适用场景

- 用 Go 构建接电话的语音客服 Agent（Twilio/Telnyx 等）
- 在浏览器中通过 WebRTC 与语音助手实时对话
- 把 Pipecat 的 Python 语音机器人迁移到 Go 部署
- 搭建支持打断的多轮语音交互机器人

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: **jargo** is a framework for real-time voice agents in Go: audio in over WebRTC,
> L73: - **Streaming voice pipeline**: STT → LLM → TTS, with prompt caching and function calling.
> L75: - **50+ providers** behind small interfaces: swap any STT, LLM or TTS without touching the rest of the pipeline.

## 星数曲线

```mermaid
xychart-beta
    title "gojargo/jargo 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 107 --> 155
    line [111, 112, 113, 114, 115, 116, 117, 119, 123, 124, 132, 140, 145, 148, 151, 151]
```

2026-11-18 111 → 2026-12-17 151（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f10c7175dd5b` · [字段定义](../../DATASET.md)*
