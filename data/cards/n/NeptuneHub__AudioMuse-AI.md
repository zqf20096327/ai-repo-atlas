# NeptuneHub/AudioMuse-AI

⭐ 3,196 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/NeptuneHub/AudioMuse-AI) · [官网](https://neptunehub.github.io/AudioMuse-AI/) · 个人维护

**给自托管音乐库做声音分析与智能播放清单的工具**

自托管服务，对本地音乐库做声学分析（librosa、CLAP 类模型），支持聚类歌单、自然语言即时歌单、音乐地图、相似歌曲歌单、Sonic Fingerprint、Song Paths、文本/歌词/录音搜索等功能，结果写入 Navidrome、Jellyfin、LMS、Lyrion、Emby、Plex 等兼容 Subsonic API 的媒体服务器，不依赖元数据或外部 API。可多服务器接入一个部署并去重分析。部署方式包括 Docker Compose/Podman、Kubernetes（含 Helm Chart，AMD64/ARM64）以及 macOS/Windows/Linux 原生安装包（内嵌 PostgreSQL）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于声音分析生成歌单，不依赖元数据与外部 API
- 自然语言即时歌单与歌词语义搜索（支持 72 种语言）
- 支持多个媒体服务器接入单一部署并自动去重分析
- 提供 Docker、Kubernetes Helm 与 macOS/Windows/Linux 原生包

## 适用场景

- 为 Navidrome/Jellyfin 自建音乐库自动生成歌单
- 用文字描述心情或场景让 AI 生成播放清单
- 录 20 秒声音找出库里正在播放的歌
- 在音乐地图里探索收藏的曲风分布

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L32: AudioMuse-AI is an opensource and self-hosted tool that uses sonic analysis to rediscover forgotten songs in your m
> L41: * **Instant Playlists**: Simply tell the AI what you want to hear-like "high-tempo, low-energy music" and it will i

## 星数曲线

```mermaid
xychart-beta
    title "NeptuneHub/AudioMuse-AI 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3042 --> 3210
    line [3056, 3059, 3062, 3069, 3077, 3086, 3093, 3097, 3103, 3106, 3112, 3123, 3127, 3133, 3138, 3141, 3150, 3158, 3165, 3171, 3172, 3177, 3182, 3192, 3196, 3196]
```

2026-12-04 3,056 → 2027-01-02 3,196（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `30edf938e2d6` · [字段定义](../../DATASET.md)*
