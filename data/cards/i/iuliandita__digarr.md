# iuliandita/digarr

⭐ 355 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/iuliandita/digarr) · [官网](https://digarr.app) · 个人维护

**自托管音乐发现工具：从收听记录挖掘专辑并送入 Lidarr**

单容器自托管应用，连接 ListenBrainz/Last.fm/Spotify/Plex 等收听与媒体库来源，扫描并生成带评分的艺人/专辑建议；用户试听预览后批准或拒绝，批准项发送到 Lidarr、slskd 或导出为 Spotify/Navidrome 等平台播放列表，支持 M3U/XSPF 导出与定时发现模式。AI 供应用于心情搜索与建议（可选，支持 Anthropic/OpenAI/Gemini/Ollama/OpenAI 兼容端点）；内嵌 PGlite 数据库，多用户实例支持 OIDC/SSO、审批策略与 15 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 推荐可选：支持 Anthropic/OpenAI/Gemini/Ollama 与 OpenAI 兼容端点
- 审批前试听预览，支持单个/批量批准与永久屏蔽
- 单容器运行，内嵌 PGlite 数据库，支持多用户与 OIDC/SSO
- 播放列表导出到 Spotify、Navidrome、Jellyfin、Emby、Plex 等

## 适用场景

- 基于 ListenBrainz/Last.fm 收听历史发现新发行与缺失专辑
- 心情搜索找艺人专辑并批准后交给 Lidarr 监控下载
- 从已连接媒体库生成并刷新 Spotify/Navidrome 播放列表
- 多人共用一个发现实例并按审批策略管理加入请求

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L11: **Self-hosted music discovery for your library.** Digarr finds artists and albums from your listening history or a 
> L44: |AI recommendations|Anthropic, OpenAI, Gemini, Ollama, OpenAI-compatible endpoints|
> L63: You need Docker and OpenSSL. An AI provider or local model is optional; only mood search and AI suggestions need on

## 星数曲线

```mermaid
xychart-beta
    title "iuliandita/digarr 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 341 --> 356
    line [342, 344, 347, 349, 350, 351, 352, 351, 354, 355, 355]
```

2026-12-04 342 → 2027-01-02 355（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `66ead3b969a8` · [字段定义](../../DATASET.md)*
