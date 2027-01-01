# GeiserX/whisper-subs

⭐ 140 · C# · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/GeiserX/whisper-subs) · [官网](https://geiserx.github.io/whisper-subs/) · 个人维护

**Jellyfin 插件：本地 AI 为无字幕影片生成字幕**

WhisperSubs 是运行在 Jellyfin 内部的字幕生成插件：扫描媒体库中无字幕的条目，用本地 AI 模型转录音频生成 SRT 字幕文件，保存在媒体文件旁，并可翻译为英文或其他 24 种欧洲语言。转录默认在用户自建的 akou 服务器上运行，也可在本机 whisper-cli 引擎或自建 worker 上运行，媒体文件不经第三方云。支持强制字幕、夜间批处理、任务优先级请求、断点续跑、用户字幕请求队列。Linux 服务器上从设置页下载引擎与模型，macOS/Windows 需自行安装 whisper-cli。支持 CUDA、Vulkan、ROCm GPU 加速，兼容 Jellyfin 10.11 与 12.1。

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

- 在 Jellyfin 内部直接转录音频生成 SRT 字幕，无需第二服务
- 支持英文音频翻译为 24 种欧洲语言（Canary，实验性）
- GPU 加速：CUDA、Vulkan、ROCm
- 可切换为 CrispASR 运行的 Qwen3-ASR 1.7B 模型（实验性）

## 适用场景

- 家庭媒体库自动补齐缺失字幕
- 观看外语影片时自动生成英文字幕
- 在不依赖第三方云的前提下自托管字幕流水线

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: **WhisperSubs** is a Jellyfin plugin that writes subtitles for the titles in your library that have none, by transc
> L21: - The engine and a model download from the settings page on Linux (macOS and Windows servers install `whisper-cli` 

## 星数曲线

```mermaid
xychart-beta
    title "GeiserX/whisper-subs 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22", "2027-01-01"]
    y-axis "stars" 129 --> 143
    line [130, 131, 132, 134, 135, 138, 141, 142, 139, 140, 140]
```

2026-12-03 130 → 2027-01-01 140（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `26128fccd238` · [字段定义](../../DATASET.md)*
