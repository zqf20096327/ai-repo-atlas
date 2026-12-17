# GeiserX/whisper-subs

⭐ 139 · C# · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/GeiserX/whisper-subs) · [官网](https://geiserx.github.io/whisper-subs/) · 个人维护

**Jellyfin 字幕插件：本地 Whisper 转录生成媒体字幕**

WhisperSubs 是一个 Jellyfin 插件，为媒体库中没有字幕的条目用本地 AI 模型转录音频生成字幕，全部处理留在用户自己的服务器上。字幕按音频语言生成并保存到媒体文件旁，可翻译为英文或从英文音频译出 24 种欧洲语言（实验性）；支持强制字幕、用户点播请求、断点续转、夜间扫描。转录默认经由旁置的 akou 服务器，也可在本机运行 Whisper 引擎或添加远程 worker；GPU 可用（CUDA/Vulkan/ROCm）时使用 GPU。通过 Jellyfin 插件仓库清单安装，兼容 Jellyfin 10.11 与 12.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地转录生成字幕，媒体不外传第三方云（除非主动配置）
- 按音频语言生成字幕并可翻译为英文/24 种欧洲语言
- 转录可分布到自有 worker 或托管端点，支持断点续转
- Linux 上从设置页下载引擎与模型，GPU 支持 CUDA/Vulkan/ROCm

## 适用场景

- 给无字幕的本地媒体库自动补齐字幕
- 家庭服务器上离线转录，媒体文件不出内网
- 为含少量外语对白的影片生成强制字幕
- 多语言家庭观影时生成翻译字幕

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: **WhisperSubs** is a Jellyfin plugin that writes subtitles for the titles in your library that have none, by transc
> L21: - The engine and a model download from the settings page on Linux (macOS and Windows servers install `whisper-cli` 
> L22: - One switch swaps the transcription model for Qwen3-ASR 1.7B (experimental), run through CrispASR; detection and E

## 星数曲线

```mermaid
xychart-beta
    title "GeiserX/whisper-subs 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 127 --> 143
    line [128, 129, 131, 130, 131, 132, 134, 135, 138, 141, 142, 139, 139]
```

2026-11-18 128 → 2026-12-17 139（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `9cb1fead054d` · [字段定义](../../DATASET.md)*
