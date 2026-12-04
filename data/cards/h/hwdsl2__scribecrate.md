# hwdsl2/scribecrate

⭐ 127 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/hwdsl2/scribecrate) · [官网](https://scribecrate.com) · 组织维护 · 中文 README

**自托管的 Whisper 语音转写 API 服务器，Docker 部署**

基于 faster-whisper 构建的自托管语音转文本服务，提供 OpenAI 兼容的转写与英文翻译端点，输出 JSON/纯文本/SRT/VTT 等格式，支持 SSE 流式返回解码片段与可选的说话人分离（sherpa-onnx 扩展）。默认以 Docker 镜像发布，CPU（amd64/arm64）与 NVIDIA GPU（:cuda 镜像，仅 amd64）均可运行；模型首次启动时下载并缓存，可配合 WHISPER_LOCAL_ONLY 离线/气隙运行。鉴权用自动生成的 Bearer token，面向公网部署建议加反向代理 HTTPS。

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

- OpenAI Whisper API 兼容端点（/v1/audio/transcriptions 与 translations）
- SSE 流式返回解码片段，无需等待整文件处理完成
- 说话人分离扩展基于 sherpa-onnx 与 pyannote segmentation-3.0 ONNX 模型
- 预缓存模型 + WHISPER_LOCAL_ONLY 支持离线运行

## 适用场景

- 在自己服务器上私有转写录音并生成字幕
- 为支持 OpenAI Whisper API 的客户端提供本地转写后端
- 无外网的隔离环境中运行语音转文字服务
- 通过 RTSP/浏览器实时音频做直播字幕（配套的 ScribeCrate Live）

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: ScribeCrate is a self-hosted speech-to-text API for transcribing audio, generating subtitles, and translating speech
> L15: - **OpenAI-compatible API:** `POST /v1/audio/transcriptions` and `POST /v1/audio/translations` endpoints for integr

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/scribecrate 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 116 --> 128
    line [119, 118, 117, 122, 123, 124, 125, 126, 127, 127]
```

2026-11-01 119 → 2026-12-04 127（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `58ed8db3e4f3` · [字段定义](../../DATASET.md)*
