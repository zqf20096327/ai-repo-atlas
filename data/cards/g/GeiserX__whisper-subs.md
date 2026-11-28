# GeiserX/whisper-subs

⭐ 130 · C# · GPL-3.0 · 推送 2026-11-24 · [GitHub](https://github.com/GeiserX/whisper-subs) · [官网](https://geiserx.github.io/whisper-subs/) · 个人维护

**Jellyfin 插件：用本地 Whisper 模型为媒体库自动生成字幕**

运行在 Jellyfin 内部的插件，为库中没有字幕的条目用本地 AI 模型转录音频生成 SRT 字幕，保存在媒体文件旁并即时刷新条目。默认通过旁路部署的 akou 服务器（Docker 容器）承载模型，也可在本机安装 whisper-cli 引擎独立运行；有 GPU 时使用 CUDA、Vulkan 或 ROCm。支持仅覆盖外语对白的强制字幕、跨自定义 worker 分发转录任务、断点续转与用户按需请求（需批准才消耗 CPU）。支持 Jellyfin 10.11 与 12.1。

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

- 按音频语言生成字幕，可译为英文或从英文译为 24 种欧洲语言
- 默认 akou 服务器承载转录，媒体不离开自控硬件
- 转录任务可分布到多个自建 worker 或托管端点
- 中断任务从最后时间戳恢复，夜间扫描跳过已检查条目

## 适用场景

- 家庭媒体服务器上为无字幕影片自动补字幕
- 为外语电影生成英文翻译字幕
- macOS/Windows 之外的平台（TrueNAS、unRAID 等）上自托管字幕生成

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: **WhisperSubs** is a Jellyfin plugin that writes subtitles for the titles in your library that have none, by transcr
> L20: - The engine and a model download from the settings page on Linux (macOS and Windows servers install `whisper-cli` 

## 星数曲线

```mermaid
xychart-beta
    title "GeiserX/whisper-subs 星数(近 15 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28"]
    y-axis "stars" 114 --> 132
    line [115, 116, 118, 119, 120, 115, 125, 124, 125, 126, 128, 129, 131, 130, 130]
```

2026-10-26 115 → 2026-11-28 130（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `63421a3c550b` · [字段定义](../../DATASET.md)*
