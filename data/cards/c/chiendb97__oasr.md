# chiendb97/oasr

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/chiendb97/oasr) · [官网](https://chiendb97.github.io/oasr/) · 个人维护

**自托管 ASR 推理服务引擎：在 NVIDIA GPU 上运行多架构语音识别模型**

面向 NVIDIA GPU 的开源语音识别推理与服务引擎，支持以单一引擎加载 Whisper、WeNet Conformer、icefall Zipformer/RNN-T、NVIDIA Nemotron、FunASR Paraformer 与 Qwen2-Audio 检查点，覆盖 CTC、RNN-T、AED、CIF、speech-LLM 五类解码，支持离线与流式两种模式。通过 OpenAI 兼容 HTTP API、WebSocket 与 gRPC 对外服务，内置自定义 CUDA/CUTLASS 内核、动态批处理与 int8/fp8 量化。首次使用时 JIT 编译内核，要求 Linux x86_64、SM75+ GPU 与 CUDA 13 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一引擎运行七种架构的 ASR 模型检查点，无需 ONNX/TensorRT 转换
- OpenAI 兼容 API（/v1/audio/transcriptions）兼容官方 openai SDK 与 curl
- WebSocket/SSE/gRPC 实时流式识别，支持词级时间戳与置信度
- 自定义 CUDA/CUTLASS 内核、CUDA-graph、paged KV cache 与 W8A8 int8/fp8 量化

## 适用场景

- 自托管语音转文字服务，替换现有 OpenAI 转录 API 的调用方
- 长音频离线批量转写并输出 SRT/VTT 字幕与词级时间戳
- 实时流式字幕或语音交互场景的并发流识别
- 在单机或多 GPU 上部署量化后的 ASR 服务以降低单位音频小时成本

## 场景标签

`语音识别` `推理引擎` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L17: **OASR** (Open Automatic Speech Recognition) is an open-source inference and serving engine for
> L20: streaming, from one engine built on custom CUDA/CUTLASS kernels, and serves them through an
> L21: **OpenAI-compatible** HTTP API, a realtime WebSocket and gRPC.

## 星数曲线

```mermaid
xychart-beta
    title "chiendb97/oasr 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-12-02 20 → 2027-01-01 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `60df839eee2e` · [字段定义](../../DATASET.md)*
