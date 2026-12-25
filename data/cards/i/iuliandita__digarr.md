# iuliandita/digarr

⭐ 352 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/iuliandita/digarr) · [官网](https://github.com/iuliandita/digarr#readme) · 个人维护

**自托管音乐发现工具：按听歌历史/心情推荐歌手与专辑**

基于 Docker 单容器运行的自托管应用，从 ListenBrainz/Last.fm/Spotify 等听歌来源扫描，生成打分的歌手与专辑推荐，用户试听、批准或拒绝后发送至 Lidarr、slskd 或导出播放列表。AI 推荐接入用户自选的提供商或本地模型；Lidarr 可选，无 Lidarr 也可独立使用。内嵌 PostgreSQL（PGlite），支持多用户隔离、OIDC/SSO、15 种语言。不含下载器或完整播放器。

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

- 按听歌历史或心情生成打分推荐，支持批准前试听与批量审批
- AI 推荐支持 Anthropic、OpenAI、Gemini、Ollama 及 OpenAI 兼容端点
- 单容器部署，内嵌 PGlite 数据库，支持本地模型保持 AI 请求不出本地
- 多用户实例隔离、OIDC/SSO、15 种语言与明暗主题

## 适用场景

- 从我的听歌历史里挖掘新歌手和缺失专辑并自动送进 Lidarr
- 通过本地模型做音乐推荐，不让请求发到外部 AI 服务
- 多人共享一个实例，各自维护推荐队列与目标
- 从已连接的音乐库生成 Spotify/媒体服务器播放列表或导出 M3U/XSPF

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L11: **Self-hosted music discovery for your library.** Digarr finds artists and albums from your listening history or a 
> L42: |AI recommendations|Anthropic, OpenAI, Gemini, Ollama, OpenAI-compatible endpoints|

## 星数曲线

```mermaid
xychart-beta
    title "iuliandita/digarr 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 335 --> 353
    line [336, 337, 338, 339, 340, 341, 342, 344, 347, 349, 350, 351, 352, 352]
```

2026-11-26 336 → 2026-12-25 352（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `35d4841774a8` · [字段定义](../../DATASET.md)*
