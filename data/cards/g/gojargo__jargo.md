# gojargo/jargo

⭐ 153 · Go · BSD-2-Clause · 推送 2026-12-18 · [GitHub](https://github.com/gojargo/jargo) · [官网](https://gojargo.dev/) · 个人维护

**Go 实时语音 AI Agent 框架：STT→LLM→TTS 流水线**

Pipecat 的 Go 移植版，用于构建实时语音 Agent：WebRTC（Pion）、WebSocket、LiveKit、电话（Twilio 等）音频接入，流式 STT→LLM→TTS 与语音到语音单模型流水线，支持打断与轮次检测（Silero VAD + Smart Turn，本地 ONNX 嵌入二进制）。50+ 供应商可互换接入，支持 MCP 工具调用、多 worker（内存/Redis/Postgres 总线）、OpenTelemetry 观测与 eval 测试。纯 Go 无 cgo，编译为单个静态二进制；运行时依赖 ONNX Runtime（可选，缺失时无打断功能）。API 尚不稳定，任一版本可变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 50+ STT/LLM/TTS/语音到语音供应商可按类别互换接入
- 轮次检测与打断：Silero VAD + Smart Turn v3，ONNX 模型嵌入二进制
- 纯 Go 音频处理（Opus/重采样），无 cgo，单个静态二进制部署
- MCP 服务器工具转为 LLM 可调用的普通函数

## 适用场景

- 用 Go 构建浏览器语音对话 Agent（WebRTC）
- 通过 Twilio/Telnyx 等接入电话语音机器人
- 从 Python Pipecat 迁移已有语音 Agent 代码
- 需要低内存高并发会话的实时语音服务部署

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
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 108 --> 157
    line [112, 113, 114, 115, 116, 117, 119, 123, 124, 132, 140, 145, 148, 151, 153, 153]
```

2026-11-20 112 → 2026-12-19 153（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `76b01979ca99` · [字段定义](../../DATASET.md)*
