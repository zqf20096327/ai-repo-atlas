# listill/Tunesync

⭐ 70 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/listill/Tunesync) · 个人维护 · 中文 README

**自托管跨平台歌单同步枢纽，覆盖 13 个音乐平台**

运行在自有 Mac、Linux、NAS 或 Docker 上的歌单同步服务，连接 QQ 音乐、网易云、Spotify、Apple Music、YouTube(音乐)、Bilibili、Tidal、Deezer、Qobuz 及 Navidrome/Jellyfin/Plex 与本地目录，支持 Append/Mirror/三向双向/1→N/N→1 拓扑与 Dry Run 预览。凭据以 SQLite + AES-256-GCM 本地加密。附带视频音乐匹配（官方 MV 优先、清晰度门槛）、库审计、每日发现、发行雷达，以及可插拔 AI（Ollama / OpenAI 兼容）和内置 61 工具的 MCP Server。AGPL-3.0，Docker 镜像支持 amd64/arm64。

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

- 13 平台歌单同步：流媒体 + Bilibili/YouTube 视频 + NAS 与本地文件夹
- 多种同步拓扑（Append/Mirror/双向三向/1→N/N→1）与 Dry Run 预览
- 可插拔 AI：Disabled / Ollama / OpenAI 兼容引擎，含 AI 批量审核与自动打标
- 内置 MCP Server：61 工具/3 资源/3 提示，适配 Claude Desktop、Cursor、Windsurf 等

## 适用场景

- 在多个国内外音乐流媒体之间持续同步歌单
- 把 Bilibili 收藏夹和 YouTube 歌单与音乐应用互相同步
- 自建 Navidrome/Jellyfin/Plex 曲库与云端歌单互通
- 用 AI 策展人按语言/年代/流派批量生成并推送歌单

## 场景标签

 · 领域:音乐工具/自托管同步

## 证据(README 行号)

> L19: Tunesync runs on your own Mac, Linux box, NAS, or Docker host to keep playlists continuously synchronized across **
> L98: |**Matching & Pluggable AI**|Coexisting priority version order (Studio / Live / Remaster) · ISRC & MusicBrainz back
> L107: Built-in **Model Context Protocol (MCP)** exposing **61 tools, 3 resources, and 3 workflow prompts** for **Antigra

## 星数曲线

```mermaid
xychart-beta
    title "listill/Tunesync 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 43 --> 72
    line [45, 55, 58, 63, 67, 68, 70]
```

2026-12-12 45 → 2026-12-18 70（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `c097dc22d5e5` · [字段定义](../../DATASET.md)*
