# NeptuneHub/AudioMuse-AI

⭐ 3,171 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/NeptuneHub/AudioMuse-AI) · [官网](https://neptunehub.github.io/AudioMuse-AI/) · 个人维护

**自托管音乐库声音分析与智能播放列表生成工具**

面向自托管媒体服务器用户的音乐库分析工具：通过声音分析（librosa、CLAP）对本地曲库做聚类、声纹指纹、歌曲路径与相似歌曲发现，生成播放列表并导出到 Navidrome、Jellyfin、LMS、Lyrion、Emby、Plex 等服务器；支持文本/歌词/录音片段搜索，不依赖元数据或外部 API。可经 Docker Compose、Kubernetes 或原生包部署，需 PostgreSQL v15，最低要求 4 核 AVX2 CPU、8 GB 内存与 NVMe SSD。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声音聚类与 Sonic Fingerprint 播放列表生成，仅分析本地曲库
- 支持同时连接多个媒体服务器并做重复歌曲检测
- 72 种语言的歌词语义搜索与 20 秒录音识曲
- 提供 Docker、Helm Chart 与 macOS/Linux/Windows 原生安装包

## 适用场景

- 为 Navidrome/Jellyfin 曲库自动生成聚类与心情播放列表
- 不联网、不依赖外部 API 的本地音乐发现
- 在家庭服务器（含树莓派）上部署音乐分析服务

## 场景标签

 · 领域:音乐/媒体服务器工具

## 证据(README 行号)

> L29: AudioMuse-AI is an opensource and self-hosted tool that uses sonic analysis to rediscover forgotten songs in your m
> L38: * **Instant Playlists**: Simply tell the AI what you want to hear-like "high-tempo, low-energy music" and it will i

## 星数曲线

```mermaid
xychart-beta
    title "NeptuneHub/AudioMuse-AI 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2994 --> 3187
    line [3010, 3013, 3023, 3029, 3039, 3052, 3056, 3059, 3062, 3069, 3077, 3086, 3093, 3097, 3103, 3106, 3112, 3123, 3127, 3133, 3138, 3141, 3150, 3158, 3165, 3171]
```

2026-11-27 3,010 → 2026-12-26 3,171（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f9f7b4ec6175` · [字段定义](../../DATASET.md)*
