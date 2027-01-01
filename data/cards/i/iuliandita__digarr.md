# iuliandita/digarr

⭐ 355 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/iuliandita/digarr) · [官网](https://digarr.app) · 个人维护

**自托管音乐发现服务：基于收听历史生成可审核的推荐**

面向自建音乐库的用户，从 ListenBrainz/Last.fm/Spotify/媒体服务器等收听来源扫描，生成带评分的艺人与专辑推荐，用户可试听、批准或拒绝后发送到 Lidarr、slskd 或导出播放列表。AI 推荐可接入云端或本地模型；通过 Docker 单容器运行，内嵌 PGlite 数据库，无需外部数据库。不含下载器与完整播放器，MusicBrainz 忙时自动降速扫描。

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

- 接入 Anthropic/OpenAI/Gemini/Ollama/OpenAI 兼容端点作为推荐来源
- 本地模型可将 AI 请求保留在本机
- 支持 Lidarr、slskd、Spotify/Navidrome/Jellyfin 等多目标发送与播放列表导出
- 多用户实例：独立队列、OIDC/SSO、15 种语言界面

## 适用场景

- 根据收听历史发现想补充进 Lidarr 的艺人与专辑
- 按心情搜索并生成可刷新的远程播放列表
- 不想用 AI 时仅靠收听来源做发现
- 多人共享一个实例并按用户分配发送目标

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L11: **Self-hosted music discovery for your library.** Digarr finds artists and albums from your listening history or a 
> L42: |AI recommendations|Anthropic, OpenAI, Gemini, Ollama, OpenAI-compatible endpoints|

## 星数曲线

```mermaid
xychart-beta
    title "iuliandita/digarr 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 340 --> 356
    line [341, 342, 344, 347, 349, 350, 351, 352, 351, 354, 355]
```

2026-12-03 341 → 2027-01-01 355（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `f149cce64003` · [字段定义](../../DATASET.md)*
