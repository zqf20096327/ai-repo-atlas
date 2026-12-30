# iuliandita/digarr

⭐ 351 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/iuliandita/digarr) · [官网](https://digarr.app) · 个人维护

**自托管音乐发现服务：为音乐库推荐艺人专辑并交付到 Lidarr**

Digarr 是一个自托管的音乐发现 Web 应用：连接 ListenBrainz、Last.fm、Spotify、Plex 等收听来源后扫描收听历史或按心情搜索，生成打分排序的专辑/艺人建议供用户试听、批准或拒绝，批准结果可发送到 Lidarr、slskd 或导出为 Spotify 与媒体服务器播放列表及 M3U/XSPF 文件。AI 建议部分支持自带 Anthropic、OpenAI、Gemini、Ollama 或任何 OpenAI 兼容端点；内嵌 PostgreSQL（PGlite）以单 Docker 容器运行，支持多用户、OIDC/SSO、15 种语言，Lidarr 为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 推荐接入 Anthropic/OpenAI/Gemini/Ollama/OpenAI 兼容端点，本地模型可保持 AI 请求本地化
- 收听来源覆盖 ListenBrainz、Last.fm、Spotify、Plex、Jellyfin、Emby、Subsonic、Discogs、Deezer
- 批准建议可发送到 Lidarr/slskd，播放列表可导出至 Spotify 与多家媒体服务器
- 内嵌 PGlite 数据库，单容器运行；支持多用户队列、OIDC/SSO 与 15 种语言

## 适用场景

- 根据我在 ListenBrainz/Last.fm 的收听历史发现缺失专辑并交给 Lidarr 抓取
- 用本地 Ollama 模型在家庭服务器上跑不外传的音乐推荐
- 为 Spotify 或自建 Jellyfin/Navidrome 库生成并定时刷新发现播放列表

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L11: **Self-hosted music discovery for your library.** Digarr finds artists and albums from your listening history or a 
> L42: |AI recommendations|Anthropic, OpenAI, Gemini, Ollama, OpenAI-compatible endpoints|

## 星数曲线

```mermaid
xychart-beta
    title "iuliandita/digarr 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-30"]
    y-axis "stars" 339 --> 353
    line [340, 341, 342, 344, 347, 349, 350, 351, 352, 351, 351]
```

2026-12-01 340 → 2026-12-30 351（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `541b7c484970` · [字段定义](../../DATASET.md)*
