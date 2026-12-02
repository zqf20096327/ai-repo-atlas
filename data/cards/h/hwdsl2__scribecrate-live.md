# hwdsl2/scribecrate-live

⭐ 41 · Shell · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/hwdsl2/scribecrate-live) · [官网](https://scribecrate.live) · 组织维护 · 中文 README

**自托管实时语音转写服务器，WebSocket 与 OpenAI 兼容 API**

基于 WhisperLive 与 faster-whisper 的自托管语音转文字服务器：通过 WebSocket 对实时麦克风音频与音频流做渐进式转写及译为英语的翻译，另提供 OpenAI 兼容的 `/v1/audio/transcriptions` REST 接口转录上传文件。支持全部 Whisper 模型、VAD 静音跳过、API key 认证、`WHISPERLIVE_LOCAL_ONLY` 离线模式（预缓存模型）。以 Docker 镜像发布，CPU 或 NVIDIA GPU 部署，支持 amd64/arm64，API key 可从挂载文件加载。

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

- WebSocket 实时转写与语音译英，渐进式分段更新
- OpenAI 兼容 REST API 转录音频文件，带 Bearer 认证
- 支持全部 Whisper 模型与 VAD，`WHISPERLIVE_LOCAL_ONLY` 离线运行
- Docker 部署，CPU 与 `:cuda` GPU 镜像，amd64/arm64

## 适用场景

- 会议直播或 RTSP 流的实时字幕生成
- 自托管转录上传的音频文件，兼容 OpenAI SDK 应用
- 无外网/隔离环境的本地语音转文字
- 从兼容 OpenAI 的客户端接入自有转写服务

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: ScribeCrate Live is a self-hosted real-time speech-to-text server powered by WhisperLive and faster-whisper. It prov
> L16: - **Speech-to-English translation:** translate speech into English over WebSocket with a suitable multilingual Whis
> L116: - A Linux server (local or cloud) with Docker installed

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/scribecrate-live 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-26", "2026-12-02"]
    y-axis "stars" 36 --> 42
    line [38, 37, 39, 41, 41]
```

2026-10-30 38 → 2026-12-02 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `8a06b9c35428` · [字段定义](../../DATASET.md)*
