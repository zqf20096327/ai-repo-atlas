# hwdsl2/scribecrate-live

⭐ 42 · Shell · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hwdsl2/scribecrate-live) · [官网](https://scribecrate.live) · 个人维护 · 中文 README

**自托管实时语音转写服务器：WebSocket 流式转写与 OpenAI 兼容 REST API**

基于 WhisperLive 与 faster-whisper 构建的自托管实时语音转文字服务器，提供 WebSocket 实时转写与语音转英语翻译，另有 OpenAI 兼容的 REST 接口（/v1/audio/transcriptions）用于音频文件转写。支持全部 Whisper 模型、VAD 静音跳过、预缓存模型的离线运行与 API-key 认证。部署方式为 Docker，可运行于 CPU 或 NVIDIA GPU（:cuda 镜像仅 amd64），镜像基于 Debian python:3.12-slim；首连时下载并缓存 Whisper base 模型（约 145 MB）。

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

- WebSocket 实时转写与语音转英语翻译，渐进式分段输出
- OpenAI 兼容 REST 接口接受 OpenAI SDK 与应用上传的音频文件
- 支持全部 Whisper 模型、VAD 与 WHISPERLIVE_LOCAL_ONLY 离线模式
- CPU 与 NVIDIA GPU（:cuda 镜像）双路径部署，支持 amd64/arm64

## 适用场景

- 为会议、直播或 RTSP 流提供实时字幕
- 在本地/私有服务器上转写音频文件而不外传音频
- 无外网的气隙环境用预缓存模型运行转写服务
- 为兼容 OpenAI SDK 的应用提供自托管转写后端

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: ScribeCrate Live is a self-hosted real-time speech-to-text server powered by WhisperLive and faster-whisper. It prov
> L13: - **Real-time WebSocket transcription:** transcribe live microphone audio or audio streams with progressive segment
> L15: - **OpenAI-compatible API:** `POST /v1/audio/transcriptions` for uploaded-file transcription from compatible OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/scribecrate-live 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-04 41 → 2027-01-02 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `0404da7f703e` · [字段定义](../../DATASET.md)*
