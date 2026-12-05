# iuliandita/digarr

⭐ 342 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/iuliandita/digarr) · [官网](https://github.com/iuliandita/digarr#readme) · 个人维护

**自托管音乐发现工具：基于收听历史生成可审批的推荐**

自托管的音乐发现服务：连接 ListenBrainz/Last.fm/Spotify 等收听来源或媒体服务器，扫描后按评分生成艺人与专辑建议，用户可预听、批准、拒绝或屏蔽，再将推荐发送到 Lidarr、slskd 或生成播放列表。AI 推荐可接入 Anthropic、OpenAI、Gemini、Ollama 或 OpenAI 兼容端点。内嵌 PGlite 数据库，单容器运行；支持多用户、OIDC/SSO、15 种语言。不含下载器或完整播放器，Lidarr 为可选。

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

- 基于收听历史的评分推荐与 Release Radar/Library Gap-Fill 模式
- 接入 Lidarr、slskd 或导出播放列表（Spotify/Navidrome 等）
- 自选 AI 提供商或本地模型，本地模型时 AI 请求不出服务器
- 多用户实例：独立队列与偏好，本地账户与 OIDC/SSO

## 适用场景

- 从收听历史中发现缺失的专辑并送入 Lidarr
- 用本地模型做推荐，保持 AI 请求本地化
- 为 Spotify 或 Navidrome/Jellyfin 等媒体服务器生成播放列表
- 多人共用一个实例，各用各的推荐队列

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L11: **Self-hosted music discovery for your library.** Digarr finds artists and albums from your listening history or a 
> L42: |AI recommendations|Anthropic, OpenAI, Gemini, Ollama, OpenAI-compatible endpoints|

## 星数曲线

```mermaid
xychart-beta
    title "iuliandita/digarr 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 314 --> 344
    line [321, 316, 327, 331, 332, 333, 335, 336, 337, 336, 337, 338, 339, 340, 341, 342, 342]
```

2026-11-02 321 → 2026-12-05 342（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a94324b626d0` · [字段定义](../../DATASET.md)*
