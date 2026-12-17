# listill/Tunesync

⭐ 68 · TypeScript · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/listill/Tunesync) · 个人维护 · 中文 README

**自托管的跨平台歌单同步中枢，覆盖13个音乐/视频平台**

本地运行于 Mac、Linux、NAS 或 Docker 的歌单元数据同步工具，在 QQ 音乐、网易云、Spotify、Apple Music、YouTube/Bilibili 视频音乐及 Navidrome/Jellyfin/Plex 本地媒体服务器之间做单向/镜像/双向同步。提供 Studio/Live/MV 版本识别、AI 非音乐内容过滤（可插接 Ollama 或 OpenAI 兼容端点）、死链扫描与跨平台救援、库审计、内置 MCP Server（61 工具）供 AI 客户端自动化操作。仅同步元数据，不下载或转码音视频；凭据以 AES-256-GCM 本地加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 平台歌单同步：追加/镜像（防清空熔断）/真三方双向/1→N/N→1
- 视频音乐匹配：官方 MV 优先、画质门限、AI 非音乐内容净化
- 内置 MCP Server（61 工具/3 资源/3 提示），支持只读安全模式
- 本地 AES-256-GCM 凭据加密与 WebDAV 加密备份

## 适用场景

- 在 QQ 音乐、网易云与 Spotify 等平台间保持歌单一致
- 把 Bilibili 收藏夹/YouTube 歌单与音乐 App 双向同步
- 将流媒体歌单接入自建 Navidrome/Jellyfin/Plex 音乐库
- 通过 MCP 让 AI 客户端代管歌单同步与库审计

## 场景标签

 · 领域:音乐工具/自托管服务

## 证据(README 行号)

> L3:  Local-first, self-hosted cross-platform music &amp; video-music playlist sync hub
> L84: |**Matching & Pluggable AI**|Studio / Live / Strict version policies · ISRC & MusicBrainz backfill · CJK/English al
> L93: Built-in **Model Context Protocol (MCP)** exposing **61 tools, 3 resources, and 3 workflow prompts** for **Antigrav

## 星数曲线

```mermaid
xychart-beta
    title "listill/Tunesync 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 43 --> 70
    line [45, 55, 58, 63, 67, 68]
```

2026-12-12 45 → 2026-12-17 68（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `485916416abe` · [字段定义](../../DATASET.md)*
