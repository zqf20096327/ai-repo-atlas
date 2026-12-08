# Neywa-Labs/mlx-audio

⭐ 8,392 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Neywa-Labs/mlx-audio) · [官网](https://www.neywalabs.ai) · 组织维护

**在 Apple Silicon 本地运行的 TTS/STT/STS 语音模型库**

基于 Apple MLX 框架的语音处理库，在 Mac 上本地运行。功能覆盖文本转语音、语音识别、语音到语音、音乐生成与视频转音频，支持 30 余种模型架构（Kokoro、Whisper、Qwen3-ASR、Parakeet 等）、多语言、语音克隆与语速调节，提供 CLI、Python API、带 3D 可视化的 Web 界面、OpenAI 兼容 REST API 及 Swift 包用于 iOS/macOS 集成。支持 3/4/6/8-bit 量化。要求 macOS 与 Apple Silicon 芯片，Python 3.11+。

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

- TTS/STT/STS/音乐生成/视频转音频多任务统一引擎
- 语音克隆、语速调节与 3-8 bit 量化支持
- OpenAI 兼容 REST API 与带 3D 可视化的 Web 界面
- Swift 包支持 iOS/macOS 集成

## 适用场景

- 在 Mac 上本地生成多语言语音与克隆声音
- 本地批量转录音频并带说话人分离/时间戳
- 通过 OpenAI 兼容 API 提供本地语音服务
- 语音增强与降噪、音频源分离处理

## 场景标签

`语音合成` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L5:  Run audio models on Apple Silicon. Text-to-speech, speech-to-text, speech-to-speech, music generation, and video-to
> L26: - Fast inference optimized for Apple Silicon (M series chips)

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-audio 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 8198 --> 8409
    line [8215, 8230, 8251, 8258, 8262, 8267, 8272, 8279, 8293, 8301, 8306, 8311, 8317, 8323, 8325, 8334, 8340, 8344, 8349, 8358, 8369, 8375, 8381, 8386, 8392, 8392]
```

2026-11-08 8,215 → 2026-12-08 8,392（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `4f9ffed6371f` · [字段定义](../../DATASET.md)*
