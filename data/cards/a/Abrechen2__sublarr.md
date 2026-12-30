# Abrechen2/sublarr

⭐ 57 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/Abrechen2/sublarr) · [官网](https://sublarr.de) · 个人维护

**给 Sonarr/Radarr 媒体库自动找齐并修复字幕，含本地 AI 翻译**

自托管的字幕管理器：按剧集搜索多个字幕站点的字幕，剔除错误集数并对结果打分，偏好 ASS 特效字幕；针对动画支持 AniDB 绝对集数顺序、Shoko Server 映射、 signs/songs 音轨与 dubtitle 识别；可对已有字幕做同步、转换、编辑和修复（含旧编码与错集文件）。通过 Sonarr/Radarr webhook 触发，或独立监视文件夹；支持向 Jellyfin/Emby/Plex/Kodi 发送刷新。可选 Subtitle Studio 提供 Whisper 转录、翻译、校对与重新计时。官方支持 Docker 部署，翻译需自行配置后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 搜索多个字幕站点并按集数过滤、打分，偏好 ASS 特效字幕
- 动画支持：AniDB 绝对集数、Shoko Server 映射、signs/songs 与 dubtitle 识别
- 字幕修复：同步、转换、编码修复、错集文件处理
- 可选 Subtitle Studio：Whisper 转录、翻译、校对与重新计时

## 适用场景

- 给 Sonarr/Rarr 管理的动画剧集自动补齐字幕
- 修复已有的错集、错编码或时间轴不准的字幕
- 无 *arr 时用文件夹监视模式独立管理字幕
- 用 Whisper 为无字幕视频转录并翻译生成字幕

## 场景标签

`语音识别` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Self-hosted subtitle manager for anime and media libraries.**
> L11: - **Subtitle Studio** (optional). Transcribe with Whisper, translate, check and retime subtitles next to the video.
> L36: Good to know: access is protected by one shared password (no user accounts), Docker is the supported way to run it,

## 星数曲线

```mermaid
xychart-beta
    title "Abrechen2/sublarr 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-18", "2026-12-21", "2026-12-27", "2026-12-30"]
    y-axis "stars" 50 --> 58
    line [51, 52, 53, 55, 57, 57]
```

2026-12-01 51 → 2026-12-30 57（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ba5ad1e0d5f1` · [字段定义](../../DATASET.md)*
