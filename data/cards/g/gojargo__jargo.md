# gojargo/jargo

⭐ 123 · Go · BSD-2-Clause · 推送 2026-12-06 · [GitHub](https://github.com/gojargo/jargo) · [官网](https://gojargo.dev/) · 个人维护

**Go 语言实时语音 AI agent 框架，Pipecat 的移植版**

jargo 是用 Go 编写的实时语音 agent 框架：通过 WebRTC/电话/LiveKit/WebSocket 接入音频，运行 STT→LLM→TTS 流水线或单模型 speech-to-speech，内置 Silero VAD 与 Smart Turn 的轮次检测与打断。50+ 服务商通过小型接口可替换。构建默认 cgo-free，无需系统依赖；运行轮次检测需 ONNX Runtime 共享库。提供示例、基准测试与 Docker 部署镜像。API 尚在变动中，仅最新版本获安全修复。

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

- STT→LLM→TTS 流水线与 speech-to-speech 单模型模式
- Silero VAD + Smart Turn v3 本地 ONNX 实现打断与轮次检测
- 50+ STT/LLM/TTS 服务商可插拔替换
- 默认 cgo-free 构建，单个静态二进制部署

## 适用场景

- 用 Go 构建浏览器 WebRTC 语音助手
- 搭建接听/外呼电话的语音 agent（Twilio/Telnyx 等）
- 部署高并发实时语音会话服务

## 场景标签

`Agent 框架` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: **jargo** is a framework for real-time voice agents in Go: audio in over WebRTC,
> L75: - **50+ providers** behind small interfaces: swap any STT, LLM or TTS without touching the rest of the pipeline.
> L201: jargo is under active development, and its public API can still change in any

## 星数曲线

```mermaid
xychart-beta
    title "gojargo/jargo 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 101 --> 125
    line [103, 109, 108, 110, 111, 112, 113, 114, 115, 116, 117, 119, 123]
```

2026-11-07 103 → 2026-12-07 123（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `80bfb5d2b1c7` · [字段定义](../../DATASET.md)*
