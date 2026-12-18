# Neywa-Labs/mlx-audio

⭐ 8,459 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Neywa-Labs/mlx-audio) · [官网](https://www.neywalabs.ai) · 组织维护

**给 Apple Silicon 用户提供本地语音生成识别的 MLX 库**

基于 Apple MLX 框架的语音库，在 Apple Silicon 上本地运行 TTS、STT、STS，并支持音乐生成与视频转音频。提供 CLI、Python API、带 3D 可视化的 Web 界面、OpenAI 兼容 REST API 及 iOS/macOS 的 Swift 包，支持 3-8 位量化、语速调节与声音克隆。要求 macOS 与 Apple Silicon（M 系列芯片）、Python 3.11+，MIT 许可，由 Neywa Labs 维护。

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

- 支持 TTS、STT、STS、音乐生成与视频转音频五类任务
- 收录数十种模型架构，含 VAD 与说话人分离
- 提供 OpenAI 兼容 REST API 与 Swift 包
- 支持 3/4/6/8 位量化与流式输出

## 适用场景

- 在 Mac 上本地生成多语言语音与克隆音色
- 本地转录音频并生成带时间戳/说话人标签的文本
- 把语音能力集成到 iOS/macOS 应用

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5:  Run audio models on Apple Silicon. Text-to-speech, speech-to-text, speech-to-speech, music generation, and video-to
> L26: - Fast inference optimized for Apple Silicon (M series chips)
> L32: - OpenAI-compatible REST API

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-audio 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 8286 --> 8469
    line [8301, 8306, 8311, 8317, 8323, 8325, 8334, 8340, 8344, 8349, 8358, 8369, 8375, 8381, 8386, 8392, 8402, 8414, 8422, 8429, 8434, 8436, 8440, 8447, 8454]
```

2026-11-19 8,301 → 2026-12-18 8,454（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `c2a88c5ec2d4` · [字段定义](../../DATASET.md)*
