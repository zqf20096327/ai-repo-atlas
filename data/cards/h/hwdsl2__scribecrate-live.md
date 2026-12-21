# hwdsl2/scribecrate-live

⭐ 41 · Shell · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/hwdsl2/scribecrate-live) · [官网](https://scribecrate.live) · 个人维护 · 中文 README

**自托管实时语音转写服务器：WebSocket 流式转写与文件转写 API**

基于 WhisperLive 与 faster-whisper 的自托管语音转文字服务器，提供 WebSocket 实时转写与语音译英（适用于直播麦克风/音频流），以及 OpenAI 兼容的 REST API（POST /v1/audio/transcriptions）用于上传文件转写。支持全部 Whisper 模型、VAD 静音跳过、离线模式（预缓存模型）与 API key 认证。通过 Docker 部署于 CPU 或 NVIDIA GPU（:cuda 镜像），镜像基于 Debian（python:3.12-slim），另有 Colab 在线试用入口。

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

- WebSocket 实时转写与语音译英（渐进式分段输出）
- OpenAI 兼容 REST API 转写上传音频文件
- 支持所有 Whisper 模型、VAD 与离线运行（WHISPERLIVE_LOCAL_ONLY）
- Docker 镜像支持 CPU 与 NVIDIA GPU（:cuda），架构 amd64/arm64

## 适用场景

- 会议或直播场景的实时字幕转写
- 批量转写上传的音频文件（兼容 OpenAI SDK 调用）
- 内网/离线环境下本地处理音频，不出服务器

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: ScribeCrate Live is a self-hosted real-time speech-to-text server powered by WhisperLive and faster-whisper. It prov
> L17: - **OpenAI-compatible API:** `POST /v1/audio/transcriptions` for uploaded-file transcription from compatible OpenAI
> L21: - **CPU and GPU support:** run on CPU or use the `:cuda` image for NVIDIA GPU acceleration.

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/scribecrate-live 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-21"]
    y-axis "stars" 38 --> 42
    line [39, 41, 41]
```

2026-11-22 39 → 2026-12-21 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `cbfd96741ea7` · [字段定义](../../DATASET.md)*
