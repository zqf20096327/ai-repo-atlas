# listill/Tunesync

⭐ 79 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/listill/Tunesync) · 个人维护 · 中文 README

**自托管音乐/视频歌单跨 13 平台同步与曲库管理中枢**

本地优先的自托管服务，运行于 Mac/Linux/NAS/Docker，提供 QQ 音乐、网易云、Spotify、Apple Music、YouTube(Music)、Bilibili、Tidal/Deezer/Qobuz 及 Navidrome/Jellyfin/Plex 等 13 个平台间的歌单同步，支持 Append/Mirror/双向/1→N 等拓扑。带 Studio/Live/MV 版本感知匹配、ISRC/MusicBrainz 回填、死链监测与升级审计、每日发现与发行雷达。AI 部分为可插拔（可禁用/Ollama/OpenAI 兼容），并内置 MCP Server 暴露 61 个工具供 agent 调用。凭据本地 AES-256-GCM 加密，AGPL-3.0 许可。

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

- 13 平台歌单同步：Append/Mirror/三方双向/1→N/N→1 拓扑与 Dry Run 预览
- 可插拔 AI：Ollama / OpenAI 兼容后端，AI 批量审核与自动打标
- Bilibili/YouTube 视频音乐生态：官方 MV 优先、画质门控、AI 内容纯化
- 内置 MCP Server（61 工具/3 资源/3 提示词）供 Claude Desktop、Cursor 等接入

## 适用场景

- 把国内流媒体与海外平台的歌单持续双向同步
- 管理 Navidrome/Jellyfin/Plex 本地曲库并做死链修复与版本升级
- 跨平台每日推荐聚合与个人口味歌单生成
- 通过 MCP 让 AI agent 自动执行同步与曲库审计任务

## 场景标签

 · 领域:音乐工具/自托管服务

## 证据(README 行号)

> L19: Tunesync runs on your own Mac, Linux box, NAS, or Docker host to keep playlists continuously synchronized across **
> L104: |**Matching & Pluggable AI**|Coexisting priority version order (Studio / Live / Remaster) · ISRC & MusicBrainz bac
> L113: Built-in **Model Context Protocol (MCP)** exposing **61 tools, 3 resources, and 3 workflow prompts** for **Antigra

## 星数曲线

```mermaid
xychart-beta
    title "listill/Tunesync 星数(近 15 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 42 --> 82
    line [45, 55, 58, 63, 67, 68, 70, 73, 74, 73, 74, 75, 78, 79, 79]
```

2026-12-12 45 → 2027-01-01 79（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a5a9a943d862` · [字段定义](../../DATASET.md)*
