# Neywa-Labs/mlx-audio

⭐ 8,402 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Neywa-Labs/mlx-audio) · [官网](https://www.neywalabs.ai) · 组织维护

**Mac 本地语音库：TTS/STT/STS 一引擎运行于 Apple Silicon**

基于 Apple MLX 框架的语音处理库，在 Apple Silicon 上本地运行文本转语音、语音转文本、语音转语音、音乐生成与视频转音频任务。支持 30+ TTS 模型、20+ STT 模型及 VAD/说话人分离模型，提供语音克隆、语速调节、3/4/6/8-bit 量化、流式输出、OpenAI 兼容 REST API 与 Swift 包集成。通过 pip/uv 安装，提供命令行、Python API 与带 3D 可视化的 Web 界面，要求 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Apple Silicon 上本地运行 TTS/STT/STS/音乐生成/视频转音频
- 收录 30+ TTS 模型与 20+ STT 模型，含语音克隆与多语言支持
- 提供 OpenAI 兼容 REST API 与 Swift 包（iOS/macOS 集成）
- 支持 3/4/6/8-bit 量化与流式输出

## 适用场景

- 在 Mac 上本地生成多语言语音与克隆声音
- 本地转录音频并生成带说话人标签的时间戳文本
- 为 iOS/macOS 应用集成语音能力
- 通过 OpenAI 兼容 API 为本地应用提供语音服务

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5:  Run audio models on Apple Silicon. Text-to-speech, speech-to-text, speech-to-speech, music generation, and video-to
> L26: - Fast inference optimized for Apple Silicon (M series chips)
> L40: pip install -U mlx-audio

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `bd7dfbd3de55` · [字段定义](../../DATASET.md)*
