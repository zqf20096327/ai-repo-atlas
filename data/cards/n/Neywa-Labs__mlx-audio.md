# Neywa-Labs/mlx-audio

⭐ 8,440 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Neywa-Labs/mlx-audio) · [官网](https://www.neywalabs.ai) · 组织维护

**在 Apple Silicon 本地运行语音模型的开源库（TTS/STT/STS）**

基于 Apple MLX 框架的语音处理库，在 Mac（Apple Silicon）本地运行文本转语音、语音转文本、语音转语音、音乐生成与视频转音频任务。支持 30+ TTS 模型、20+ STT 模型、VAD/说话人分离与声源分离模型，提供命令行、Python API、带 3D 可视化的 Web 界面、OpenAI 兼容 REST API，以及用于 iOS/macOS 集成的 Swift 包；支持 3–8 比特量化。需要 Python 3.11+，pip/uv 安装或源码开发安装。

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

- TTS、STT、STS、音乐生成、视频转音频统一在一个引擎中
- 针对 Apple Silicon M 系列芯片优化推理
- 提供 OpenAI 兼容 REST API 与 Swift 包集成途径
- 支持 3/4/6/8 比特量化与语音克隆

## 适用场景

- 在 Mac 本地生成多语言语音与克隆音色
- 本地转录音频为带时间戳的文本
- 搭建本地语音对话/实时语音交互应用

## 场景标签

`语音合成` `语音识别` `语音 Agent` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L5:  Run audio models on Apple Silicon. Text-to-speech, speech-to-text, speech-to-speech, music generation, and video-to
> L26: - Fast inference optimized for Apple Silicon (M series chips)
> L32: - OpenAI-compatible REST API

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-audio 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 8263 --> 8456
    line [8279, 8293, 8301, 8306, 8311, 8317, 8323, 8325, 8334, 8340, 8344, 8349, 8358, 8369, 8375, 8381, 8386, 8392, 8402, 8414, 8422, 8429, 8434, 8436, 8440]
```

2026-11-17 8,279 → 2026-12-16 8,440（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `5e4fe2572705` · [字段定义](../../DATASET.md)*
