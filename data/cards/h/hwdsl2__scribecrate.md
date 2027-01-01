# hwdsl2/scribecrate

⭐ 201 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hwdsl2/scribecrate) · [官网](https://scribecrate.com) · 组织维护 · 中文 README

**自托管 Whisper 语音转写 API 服务器（Docker 部署）**

基于 faster-whisper 的自托管语音转写服务器：提供 OpenAI 兼容的转写与英译端点，输出 JSON/SRT/VTT 等格式，支持 SSE 流式返回。可选 sherpa-onnx 扩展做说话人分离；支持 tiny 到 large-v3 等多档 Whisper 模型与 int8/float16 量化；预缓存模型后可离线（WHISPER_LOCAL_ONLY）运行。以 Docker 镜像分发，CPU（amd64/arm64）或 NVIDIA GPU（仅 amd64）运行，默认 base 模型约需 700 MB 内存；另有基于 WhisperLive 的实时流版本 ScribeCrate Live。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容的 /v1/audio/transcriptions 与 /v1/audio/translations 端点
- 说话人分离（sherpa-onnx + pyannote 模型）与 SSE 流式转写
- JSON/文本/SRT/VTT 输出，支持词级时间戳
- 预缓存模型 + WHISPER_LOCAL_ONLY 实现离线/气隙部署

## 适用场景

- 把会议录音上传后转写并生成 SRT 字幕
- 为支持 OpenAI Whisper API 的客户端提供私有本地转写后端
- 内网/离线环境中运行语音转写与英文翻译服务
- 直播/浏览器音频的实时字幕（配合 ScribeCrate Live）

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: ScribeCrate is a self-hosted speech-to-text API for transcribing audio, generating subtitles, and translating speech
> L15: - **OpenAI-compatible API:** `POST /v1/audio/transcriptions` and `POST /v1/audio/translations` endpoints for integr
> L20: - **CPU and GPU support:** run on CPU or accelerate inference with an NVIDIA GPU using the `:cuda` image.

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/scribecrate 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 120 --> 208
    line [127, 128, 129, 130, 163, 191, 201]
```

2026-12-03 127 → 2027-01-01 201（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ced4c1112b42` · [字段定义](../../DATASET.md)*
