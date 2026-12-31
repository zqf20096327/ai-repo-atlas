# hwdsl2/whisper-install

⭐ 13 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/hwdsl2/whisper-install) · 个人维护

**一键在 Linux 上装 Whisper 语音转写 API 服务器**

一个 Bash 安装脚本，在 Ubuntu/Debian/AlmaLinux/Rocky/CentOS/RHEL/Fedora 上自动部署基于 faster-whisper 的自托管语音转写 API 服务器，提供 OpenAI 兼容的 /v1/audio/transcriptions 与 /v1/audio/translations 端点。支持自动或交互式安装、systemd 服务、API key 认证、SSE 流式返回、词级时间戳、JSON/SRT/VTT 多种输出格式，以及用预缓存模型离线运行；音频保留在本机服务器处理。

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

- OpenAI 兼容的转写与翻译 API（OpenAI SDK 客户端可直接接入）
- SSE 流式返回与词级时间戳/置信度输出
- WHISPER_LOCAL_ONLY 预缓存模型离线运行
- 自动安装脚本配置 systemd 服务并生成 API key

## 适用场景

- 在自有服务器上部署音频转写服务，音频不出内网
- 让现有支持 OpenAI audio API 的应用切换到自托管后端
- 离线环境下用预缓存模型做语音识别
- 为视频批量生成 SRT/VTT 字幕

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: This script installs and configures a self-hosted Whisper speech-to-text API server powered by faster-whisper, provi
> L90: 4. Installs `faster-whisper`, `fastapi`, `uvicorn`, and `python-multipart`

## 星数曲线

```mermaid
xychart-beta
    title "hwdsl2/whisper-install 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-26", "2026-12-31"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-02 11 → 2026-12-31 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `cf07ad6ee9d6` · [字段定义](../../DATASET.md)*
