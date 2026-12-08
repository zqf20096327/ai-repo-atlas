# matusstas/openai-whisper-microservice

⭐ 25 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/matusstas/openai-whisper-microservice) · [官网](https://hub.docker.com/r/matusstas/openai-whisper-microservice) · 个人维护

**自托管 Whisper 语音转文字 API：Docker 内提供转写与字幕输出**

基于 OpenAI Whisper 的自托管语音转文字微服务，以 Docker 运行于 CPU 或 NVIDIA GPU，提供 REST API 下载模型、检测音频语言并转写/翻译为文本或字幕（SRT/VTT）。同时暴露与 OpenAI API 相同的 /v1/audio/transcriptions 与 /v1/audio/translations 端点，官方 OpenAI SDK 或任何 OpenAI 兼容工具可直接指向自有服务器。通过环境变量配置 API key、模型预加载、内存中模型上限与设备选择，转写请求串行排队执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 15 个端点：模型下载（SHA256 校验）、语言检测、转写/翻译
- 兼容 OpenAI /v1/audio 端点，官方 SDK 直接可用
- 支持 6 种模型规格（含 turbo），输出 json/srt/vtt/txt/tsv
- 环境变量配置 API_KEY 鉴权、模型 LRU 加载上限与 DEVICE 选择

## 适用场景

- 在自己服务器上替代调用云端转写 API
- 为音视频文件批量生成 SRT/VTT 字幕
- 给 OpenAI 兼容工具接入本地语音转写后端
- 检测录音的语言并按概率排序

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: Self-hosted speech-to-text microservice built on OpenAI Whisper. It runs in Docker, on CPU or NVIDIA GPU, and gives 
> L11: It also provides the same audio endpoints as OpenAI's API (`/v1/audio/transcriptions` and `/v1/audio/translations`)
> L376: Transcribe or translate audio with a Whisper ASR model. Any format that ffmpeg can read works, video files too.

## 星数曲线

```mermaid
xychart-beta
    title "matusstas/openai-whisper-microservice 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-04 25 → 2026-12-08 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5f1a85002def` · [字段定义](../../DATASET.md)*
