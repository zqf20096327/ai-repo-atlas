# Neywa-Labs/mlx-audio

⭐ 8,436 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Neywa-Labs/mlx-audio) · [官网](https://www.neywalabs.ai) · 组织维护

**Mac 本地语音引擎库：文字转语音、语音识别与语音转语音**

基于 Apple MLX 框架的本地语音推理库，面向在 Apple Silicon（M 系列芯片）Mac 上运行语音模型的用户。功能覆盖 TTS、STT、STS、音乐生成与视频转音频，支持数十种模型架构、多语言、声音克隆、语速控制、3/4/6/8-bit 量化。提供命令行工具、Python API、带 3D 可视化的 Web 界面、OpenAI 兼容 REST API 及 iOS/macOS 的 Swift 包。通过 pip/uv 安装，模型从 mlx-community 等 Hugging Face 仓库加载。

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

- TTS/STT/STS/音乐生成/视频转音频统一引擎，本地运行于 Apple Silicon
- 支持 3-bit 到 8-bit 量化与流式生成
- 提供 OpenAI 兼容 REST API 与 Web 界面
- 数十种模型可选，含声音克隆与多语言支持

## 适用场景

- 在 Mac 上离线批量生成多语言配音
- 本地转录会议或音频文件并输出时间戳
- 为 iOS/macOS 应用集成语音合成能力
- 声音克隆与对话式语音交互实验

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5:  Run audio models on Apple Silicon. Text-to-speech, speech-to-text, speech-to-speech, music generation, and video-to
> L26: - Fast inference optimized for Apple Silicon (M series chips)
> L32: - OpenAI-compatible REST API

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-audio 星数(近 24 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 8264 --> 8451
    line [8279, 8293, 8301, 8306, 8311, 8317, 8323, 8325, 8334, 8340, 8344, 8349, 8358, 8369, 8375, 8381, 8386, 8392, 8402, 8414, 8422, 8429, 8434, 8436]
```

2026-11-16 8,279 → 2026-12-15 8,436（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `707823112ac4` · [字段定义](../../DATASET.md)*
