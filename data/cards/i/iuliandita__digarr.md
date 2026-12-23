# iuliandita/digarr

⭐ 352 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/iuliandita/digarr) · [官网](https://github.com/iuliandita/digarr#readme) · 个人维护

**自托管音乐发现工具：从听歌记录生成推荐并送入 Lidarr**

面向自建音乐库的音乐发现服务：接入 ListenBrainz/Last.fm/Spotify 等听歌来源，扫描后生成带评分的艺人/专辑推荐，用户预览、批准或拒绝后可发送至 Lidarr、slskd 或导出为播放列表。支持按心情/艺人搜索、定时发现模式、多用户实例与 OIDC/SSO。AI 推荐可配置 Anthropic、OpenAI、Gemini、Ollama 或本地模型，可跳过；不含下载器与完整播放器，Lidarr 为可选。单容器运行，内置 PGlite 数据库。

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

- AI 推荐支持云端与本地模型（Ollama、OpenAI 兼容端点）
- 推荐需人工审核：预览、批准、拒绝或永久屏蔽
- 多来源扫描：ListenBrainz/Last.fm/Spotify/Plex/Jellyfin/Emby/Subsonic/Discogs
- 多用户实例：独立队列与偏好，支持 OIDC/SSO 与 15 种语言

## 适用场景

- 从我的听歌历史里找新艺人和遗漏专辑
- 把审核过的推荐一键发到 Lidarr 或 slskd
- 给 Spotify 或 Navidrome 生成并同步播放列表
- 家庭服务器上自托管、多人共用的发现服务

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L11: **Self-hosted music discovery for your library.** Digarr finds artists and albums from your listening history or a 
> L42: |AI recommendations|Anthropic, OpenAI, Gemini, Ollama, OpenAI-compatible endpoints|
> L59: You need Docker and access to an AI provider or local model. Digarr includes an embedded PostgreSQL database (PGlit

## 星数曲线

```mermaid
xychart-beta
    title "iuliandita/digarr 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 335 --> 353
    line [337, 336, 337, 338, 339, 340, 341, 342, 344, 347, 349, 350, 351, 352]
```

2026-11-24 337 → 2026-12-23 352（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9d91a62d3c5e` · [字段定义](../../DATASET.md)*
