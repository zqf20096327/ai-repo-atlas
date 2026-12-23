# matusstas/openai-whisper-microservice

⭐ 25 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/matusstas/openai-whisper-microservice) · [官网](https://hub.docker.com/r/matusstas/openai-whisper-microservice) · 个人维护

**自托管的 Whisper 语音转文字 Docker API 服务**

基于 OpenAI Whisper 的自托管语音转文字服务，以 Docker 容器运行，通过 HTTP 上传音视频文件，返回纯文本、SRT/VTT 字幕或带时间戳的 JSON。提供与 OpenAI API 相同的 /v1/audio/transcriptions 与 /v1/audio/translations 端点，改 base URL 即可使用官方 OpenAI SDK。支持 100 种语言转录与译英，CPU 或 NVIDIA GPU 运行，模型经 API 下载并存于 Docker 卷，含 Silero VAD 语音活动检测与 API_KEY 鉴权配置。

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

- 兼容 OpenAI /v1/audio 端点，官方 SDK 改 base URL 即可接入
- 输出 txt/tsv/JSON、SRT/VTT 字幕，支持 ffmpeg 可读的音视频格式
- 六种模型规格可选，通过 API 后台下载并持久化到 Docker 卷
- 内置 Silero VAD 过滤静音段，环境变量配置端口、并发与设备

## 适用场景

- 在自有服务器上转录音视频文件且音频不出服务器
- 为视频批量生成 SRT/VTT 字幕
- 用自托管端点替换 OpenAI 语音 API 调用
- 将任意语言语音翻译为英文文本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: A self-hosted speech-to-text service built on OpenAI Whisper. Run it in Docker, send it a file over HTTP and get ba
> L23: * **Swap it in for OpenAI's API**: it has the same `/v1/audio/transcriptions` and `/v1/audio/translations` endpoint
> L43: You need Docker. Nothing else, no Python, no ffmpeg.

## 星数曲线

```mermaid
xychart-beta
    title "matusstas/openai-whisper-microservice 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-23"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-04 25 → 2026-12-23 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a39953e4e515` · [字段定义](../../DATASET.md)*
