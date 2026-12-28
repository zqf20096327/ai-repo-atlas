# Neywa-Labs/mlx-audio

⭐ 8,525 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Neywa-Labs/mlx-audio) · [官网](https://www.neywalabs.ai) · 组织维护

**面向 Apple Silicon 用户的本地语音 TTS/STT/STS 推理库**

基于 Apple MLX 框架的语音处理库，在 Apple Silicon 上本地运行文本转语音、语音转文本、语音转语音、音乐生成与视频转音频。提供 CLI、Python API、带 3D 可视化的 Web 界面、OpenAI 兼容 REST API 及 iOS/macOS Swift 包。支持 30+ TTS 模型与 30+ STT 模型、语音克隆、语速调节与 3-8 位量化；硬件限定 macOS 与 M 系列芯片。MIT 许可，Python 3.11+。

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

- TTS、STT、STS、音乐生成、视频转音频统一引擎，本地运行于 Apple Silicon
- 支持语音克隆、语速控制与 3/4/6/8-bit 量化
- 提供 OpenAI 兼容 REST API 与交互式 Web 界面
- 收录 30+ TTS、30+ STT 模型及 VAD/说话人分离模型

## 适用场景

- 在 Mac 上离线生成语音或克隆音色
- 本地转录多语言音频为文字
- 通过 OpenAI 兼容 API 在本地搭建语音服务
- 集成 Swift 包为 iOS/macOS 应用加入语音功能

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
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 8326 --> 8543
    line [8344, 8349, 8358, 8369, 8375, 8381, 8386, 8392, 8402, 8414, 8422, 8429, 8434, 8436, 8440, 8447, 8454, 8459, 8469, 8478, 8489, 8494, 8503, 8510, 8512, 8517, 8525]
```

2026-11-29 8,344 → 2026-12-28 8,525（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d878c1a2517d` · [字段定义](../../DATASET.md)*
