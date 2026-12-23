# iuliandita/digarr

⭐ 352 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/iuliandita/digarr) · [官网](https://github.com/iuliandita/digarr#readme) · 个人维护

**自托管音乐发现工具：从听歌历史找艺人专辑并推送**

面向自建音乐库的单容器音乐发现应用：连接 ListenBrainz、Last.fm、Spotify、Plex、Jellyfin 等收听与媒体库来源，按评分生成艺人与专辑建议，支持试听、批准/拒绝/屏蔽，并将批准结果发送到 Lidarr 或 slskd，或生成播放列表（Spotify、Navidrome、Jellyfin 等目标，可导出 M3U/XSPF）。内嵌 PGlite 数据库，支持多用户隔离、OIDC/SSO、审批策略与调度运行。AI 推荐为可选：自带 Anthropic/OpenAI/Gemini/Ollama/OpenAI 兼容端点，也可跳过仅依赖收听数据。不含下载器与完整播放器。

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

- 从收听历史或心情出发生成评分建议，含 Release Radar 与专辑补缺模式
- 批准结果发送到 Lidarr/slskd，或生成/刷新播放列表并支持 M3U/XSPF 导出
- AI 推荐为可选，支持 Ollama 等本地模型使 AI 请求本地化
- 内嵌 PGlite 数据库单容器运行，多用户隔离与 OIDC/SSO、15 种语言

## 适用场景

- 为家庭媒体服务器（Plex/Jellyfin/Emby）发现新发行和缺失专辑
- 用 Lidarr 或 slskd 补齐音乐库并先行人工审核建议
- 生成并同步到 Spotify/Navidrome 等的发现类播放列表
- 多人共享实例，各用户独立队列与目标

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dcb477f6f219` · [字段定义](../../DATASET.md)*
