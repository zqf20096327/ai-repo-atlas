# gojargo/jargo

⭐ 151 · Go · BSD-2-Clause · 推送 2026-12-15 · [GitHub](https://github.com/gojargo/jargo) · [官网](https://gojargo.dev/) · 个人维护

**Go 实时语音 AI agent 框架，Pipecat 的移植**

jargo 是用 Go 编写的实时语音 agent 框架，架构移植自 Python 的 Pipecat，保留 frames/processors/pipeline 模型与 RTVI 协议。它提供 WebRTC（Pion）、WebSocket、LiveKit、电话媒体流等传输层，运行 STT → LLM → TTS 流水线或单模型语音到语音 agent，内置 Silero VAD 与 Smart Turn v3（本地 ONNX、嵌入二进制）实现轮次检测与插话打断。默认构建无 cgo；运行插话功能需运行时加载 ONNX Runtime 共享库。作者给出与 Pipecat 的基准对比数据，注明为框架自身开销。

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

- 50+ 供应商通过小接口接入，可替换任一 STT/LLM/TTS
- Silero VAD + Smart Turn v3 本地 ONNX 模型嵌入二进制，支持轮次与打断
- 默认 cgo-free 构建，单个静态二进制部署
- 与 Pipecat 兼容：RTVI 协议 2.4.0 及 /api/offer WebRTC 信令

## 适用场景

- 用 Go 构建网页端实时语音对话 agent
- 接入 Twilio/Telnyx 等电话流做呼入呼出语音 bot
- 从 Pipecat 迁移既有语音 bot 到 Go 部署
- 本地或云端运行单模型语音到语音 agent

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `af65f8c13eed` · [字段定义](../../DATASET.md)*
