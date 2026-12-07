# giuseppe99barchetta/SuggestArr

⭐ 1,411 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/giuseppe99barchetta/SuggestArr) · [官网](https://giuseppe99barchetta.github.io/SuggestArr/) · 个人维护

**根据 Jellyfin/Plex/Emby 观看记录自动向 Seer 发起影视推荐请求**

SuggestArr 读取媒体服务器上的观看历史，通过 TMDb 或 OpenAI 兼容 LLM 生成相似片单，并自动向 Jellyseerr/Overseerr/Ombi 或直接向 Radarr/Sonarr 发送下载请求。提供 Web 界面管理任务调度、用户、请求审批与实时日志；支持按地区流媒体可用性、画质与用户维度过滤，可清理无人收藏的旧请求，支持 SQLite/PostgreSQL/MySQL 存储。Docker 部署，也在 TrueNAS SCALE 与 Unraid 应用目录中提供；LLM 为可选项，默认可用 TMDb 推荐。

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

- 以 TMDb 或任意 OpenAI 兼容 LLM 生成推荐并附推荐理由
- AI Search：自然语言描述想看内容后一键请求
- 请求控制：审批、任务暂停、自动拒绝过期请求
- 提供 REST API 与 Swagger UI，支持三种数据库

## 适用场景

- 家庭媒体库根据观看记录自动补充相似新片
- 为观看临近结局的剧集自动请求下一季
- 通过自然语言搜索想看的内容并直接发起下载

## 场景标签

`工作流自动化` `推荐系统` · 领域:效率与自动化

## 证据(README 行号)

> L10: SuggestArr automates media recommendations and download requests based on what you watch on **Jellyfin**, **Plex** 
> L15: - **Recommendations** from TMDb, or from any OpenAI-compatible LLM (OpenAI, Ollama, OpenRouter, LiteLLM…) with a sh

## 星数曲线

```mermaid
xychart-beta
    title "giuseppe99barchetta/SuggestArr 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1350 --> 1416
    line [1355, 1380, 1382, 1383, 1389, 1390, 1391, 1392, 1393, 1395, 1396, 1398, 1399, 1400, 1402, 1403, 1405, 1409, 1411]
```

2026-11-07 1,355 → 2026-12-07 1,411（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6541d999a3cc` · [字段定义](../../DATASET.md)*
