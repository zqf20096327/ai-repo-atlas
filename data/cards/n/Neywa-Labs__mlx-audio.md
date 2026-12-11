# Neywa-Labs/mlx-audio

⭐ 8,414 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Neywa-Labs/mlx-audio) · [官网](https://www.neywalabs.ai) · 组织维护 · 中文 README

**在 Apple Silicon Mac 本地运行的语音任务引擎库**

基于 Apple MLX 框架的语音库，覆盖文本转语音（TTS）、语音转文本（STT）、语音转语音（STS）、音乐生成与视频转音频。针对 M 系列芯片优化推理，支持多语言、声音克隆、语速调节、3/4/6/8-bit 量化，提供命令行、Python API、OpenAI 兼容 REST API、带 3D 可视化的 Web 界面及 iOS/macOS 的 Swift 包。需 macOS 与 Apple Silicon 硬件，Python 3.11+，MIT 许可，pip/uv 安装。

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

- TTS/STT/STS/音乐生成/视频转音频统一引擎，支持数十种模型架构
- 针对 Apple Silicon M 系列芯片优化的本地推理
- 3-bit 至 8-bit 量化与 OpenAI 兼容 REST API
- 声音克隆、语速调节、多语言支持及 Swift 包用于 iOS/macOS 集成

## 适用场景

- 在 Mac 上本地生成多语言语音与克隆音色
- 本地转录音频并生成带说话人标签与时间戳的字幕
- 通过 OpenAI 兼容 API 在本地部署语音服务
- 语音降噪、说话人分离等音频处理任务

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5:  Run audio models on Apple Silicon. Text-to-speech, speech-to-text, speech-to-speech, music generation, and video-to
> L26: - Fast inference optimized for Apple Silicon (M series chips)
> L27: - Multiple model architectures for TTS, STT, STS, music generation, and video-to-audio

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-audio 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 8243 --> 8429
    line [8258, 8262, 8267, 8272, 8279, 8293, 8301, 8306, 8311, 8317, 8323, 8325, 8334, 8340, 8344, 8349, 8358, 8369, 8375, 8381, 8386, 8392, 8402, 8414, 8414]
```

2026-11-12 8,258 → 2026-12-11 8,414（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `08fe64d64df4` · [字段定义](../../DATASET.md)*
