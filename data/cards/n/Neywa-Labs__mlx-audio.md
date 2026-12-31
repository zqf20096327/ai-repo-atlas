# Neywa-Labs/mlx-audio

⭐ 8,561 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Neywa-Labs/mlx-audio) · [官网](https://www.neywalabs.ai) · 组织维护 · 中文 README

**在 Apple Silicon 上本地运行 TTS/STT/STS 的语音推理库**

基于 Apple MLX 框架构建的语音库，覆盖文本转语音（TTS）、语音转文本（STT）、语音到语音（STS）、音乐生成与视频转音频。模型列表收录数十种架构（Kokoro、Qwen3-TTS、Whisper、Parakeet、MOSS-TTS、Silero VAD、说话人分离模型等），提供命令行、Python API、Web 界面、OpenAI 兼容 REST API 与 Swift 包。支持 3-8 位量化、语速调节、声音克隆、多语言与流式输出。仅面向 macOS Apple Silicon（M 系列芯片），Python 3.11+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TTS/STT/STS/音乐生成/视频转音频统一引擎
- 支持 3/4/6/8 位量化与流式输出
- 提供 OpenAI 兼容 REST API、Web 界面与 iOS/macOS Swift 包
- 内置 VAD 与说话人分离模型支持

## 适用场景

- 在 Mac 上本地生成多语言语音与声音克隆
- 本地转录音频并生成带时间戳的文本
- 搭建本地语音服务 API 供应用调用
- 对音频做说话人分离与语音活动检测

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5:  Run audio models on Apple Silicon. Text-to-speech, speech-to-text, speech-to-speech, music generation, and video-to
> L26: - Fast inference optimized for Apple Silicon (M series chips)
> L27: - Multiple model architectures for TTS, STT, STS, music generation, and video-to-audio

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-audio 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 8328 --> 8582
    line [8349, 8358, 8369, 8375, 8381, 8386, 8392, 8402, 8414, 8422, 8429, 8434, 8436, 8440, 8447, 8454, 8459, 8469, 8478, 8489, 8494, 8503, 8510, 8512, 8517, 8525, 8561]
```

2026-12-01 8,349 → 2026-12-31 8,561（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `0001e66a565c` · [字段定义](../../DATASET.md)*
