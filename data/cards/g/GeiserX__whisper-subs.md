# GeiserX/whisper-subs

⭐ 139 · C# · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/GeiserX/whisper-subs) · [官网](https://geiserx.github.io/whisper-subs/) · 个人维护

**Jellyfin 字幕插件：本地 Whisper 模型为无字幕影片生成字幕**

运行在 Jellyfin 内部的插件，扫描媒体库中无字幕的条目，用本地 AI 模型转录音轨生成 .srt 字幕文件，保存在媒体文件旁并即时刷新。默认通过旁置的 akou 服务器运行模型（支持 30 种语言），也可切换为本机 whisper-cli 引擎；英文音轨可译为 24 种欧洲语言（实验性）。支持按需生成请求、夜间批量扫描断点续传、多 worker 分发。Linux 从设置页下载引擎与模型，macOS/Windows 需自行安装 whisper-cli；兼容 Jellyfin 10.11 与 12.1。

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

- 为无字幕条目在音频原语言生成字幕并即时刷新
- 支持 CUDA/Vulkan/ROCm GPU 加速
- 可配置远程 worker 池或托管端点分发转录任务
- 中断任务从上次时间戳恢复，夜间扫描跳过已检查条目

## 适用场景

- 家庭媒体服务器自动为缺字幕的影片生成字幕
- 为外语影片补充英文字幕
- 对少量外语对白生成强制字幕

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: **WhisperSubs** is a Jellyfin plugin that writes subtitles for the titles in your library that have none, by transc
> L21: - The engine and a model download from the settings page on Linux (macOS and Windows servers install `whisper-cli` 
> L46: A few minutes later the player offers a subtitle track named **WhisperSubs**, and `<title>.<lang>.WhisperSubs.srt` 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b25556fb128d` · [字段定义](../../DATASET.md)*
