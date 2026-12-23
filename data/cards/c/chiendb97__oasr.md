# chiendb97/oasr

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/chiendb97/oasr) · [官网](https://chiendb97.github.io/oasr/) · 个人维护

**自托管 ASR 推理服务引擎：一个服务跑多种语音识别模型**

面向 NVIDIA GPU 的开源语音识别推理与服务引擎，支持加载 Whisper、WeNet Conformer、icefall Zipformer/RNN-T、NVIDIA Nemotron、FunASR Paraformer、Qwen2-Audio 七种架构的已发布 checkpoint，无需导出转换；提供 OpenAI 兼容 HTTP API、WebSocket 与 gRPC 流式接口，内置 CUDA/CUTLASS 自定义内核（首次使用 JIT 编译）、动态 batching、W8A8 int8/fp8 量化。要求 Linux x86_64、SM75+ GPU、CUDA 13 工具链。面向需要自部署语音转写 API 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七种架构、五类解码家族（CTC/RNN-T/AED/NAR/speech-LLM）单引擎运行
- OpenAI 兼容 /v1/audio/transcriptions，官方 openai SDK 改 base-URL 即用
- WebSocket/SSE/gRPC 双向流式识别，动态 batching 与 paged KV cache
- W8A8 int8/fp8 量化与 SmoothQuant 校准（oasr quantize）

## 适用场景

- 自托管一套 OpenAI 兼容的语音转写 API
- 实时流式字幕或会议转写
- 在本地 GPU 上跑 FunASR/icefall/WeNet 的 checkpoint 而不改造导出

## 场景标签

`语音识别` `推理引擎` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L17: **OASR** (Open Automatic Speech Recognition) is an open-source inference and serving engine for
> L20: streaming, from one engine built on custom CUDA/CUTLASS kernels, and serves them through an
> L25: - **A self-hosted, OpenAI-compatible speech-to-text API.** Clients of `/v1/audio/transcriptions`,

## 星数曲线

```mermaid
xychart-beta
    title "chiendb97/oasr 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-24 20 → 2026-12-23 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5fc7c0622e81` · [字段定义](../../DATASET.md)*
