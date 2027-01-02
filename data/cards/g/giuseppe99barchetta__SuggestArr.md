# giuseppe99barchetta/SuggestArr

⭐ 1,445 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/giuseppe99barchetta/SuggestArr) · [官网](https://giuseppe99barchetta.github.io/SuggestArr/) · 个人维护

**根据 Jellyfin/Plex/Emby 观看记录自动发起影视下载请求**

自托管的媒体自动化工具：读取媒体服务器观看历史，通过 TMDb 或 OpenAI 兼容 LLM 生成相似片推荐，并经 Seerr 或直接向 Radarr/Sonarr 自动发起下载请求。支持多用户与审批流、AI 搜索、定时任务、清理自动化、续季跟进、Telegram/Discord 评分提示，提供 Web 界面与 REST API。需 Docker 或 Python 3 与 TMDb API key，数据库可选 SQLite/PostgreSQL/MySQL。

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

- 从 Jellyfin/Plex/Emby 观看历史生成推荐并自动请求下载
- TMDb 或任意 OpenAI 兼容 LLM（Ollama/OpenRouter/LiteLLM）作为推荐来源
- AI 搜索：自然语言描述想看的内容并一键请求
- 可选审批流、待处理暂停、过期请求自动拒绝等请求控制

## 适用场景

- 家庭媒体服务器根据观看记录自动补充相似影片
- 多用户环境下先审批再向 Radarr/Sonarr 发起下载
- 追剧到季末自动请求下一季

## 场景标签

`工作流自动化` `推荐系统` · 领域:效率与自动化

## 证据(README 行号)

> L17: SuggestArr automates media recommendations and download requests based on what you watch on **Jellyfin**, **Plex** 
> L23: - **TMDb or AI**: similar titles from TMDb, or from any OpenAI-compatible LLM, including a local one such as Ollama
> L30: - **Recommendations** from TMDb, or from any OpenAI-compatible LLM (OpenAI, Ollama, OpenRouter, LiteLLM…) with a sh

## 星数曲线

```mermaid
xychart-beta
    title "giuseppe99barchetta/SuggestArr 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1399 --> 1448
    line [1403, 1405, 1409, 1411, 1414, 1416, 1418, 1420, 1421, 1422, 1423, 1426, 1429, 1430, 1431, 1434, 1435, 1436, 1437, 1441, 1442, 1444, 1444]
```

2026-12-04 1,403 → 2027-01-02 1,444（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5e192ff6ac0d` · [字段定义](../../DATASET.md)*
