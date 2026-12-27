# stevezau/shortlist

⭐ 126 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/stevezau/shortlist) · [官网](https://shortlistapp.dev/) · 个人维护

**为 Plex 每个用户生成私人推荐行的 Docker 服务**

Shortlist 基于 Plex 每个账户的观看历史与库内容，生成个性化推荐行（Picked for You、Because you watched、季节/主题行等），并通过隐藏过滤使各用户互不可见对方行。支持七种行类型、受众与排程设置、观看数据仪表盘、DRY_RUN 安全模式，可选拉取 Radarr/Sonarr/Overseerr 请求补片，AI 可选接入（本地或云端模型）用于网络搜索与主题行描述；通过 MCP 暴露 AI 助手管理接口。仅支持 Plex，需 Docker 与 TMDB API key。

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

- 七种行类型，各行可设受众与排程
- 按账户隐藏过滤，其他账户看不到他人推荐行
- AI 可选：Claude/GPT/Gemini 或 Ollama/LM Studio 本地模型
- AI 助手可经 MCP 查看/管理，敏感变更需批准

## 适用场景

- 给家庭 Plex 服务器每个成员定制首页推荐行
- 节日/主题推荐行按季节自动出现和隐藏
- 库里没有的推荐自动发到 Radarr/Overseerr 请求

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L17:  One Docker container. AI optional.
> L41: - **AI (optional):** Claude, GPT, Gemini, or a local model through Ollama or LM Studio.

## 星数曲线

```mermaid
xychart-beta
    title "stevezau/shortlist 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 112 --> 127
    line [113, 114, 115, 116, 118, 120, 121, 122, 125, 126, 126]
```

2026-11-28 113 → 2026-12-27 126（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `528846c0ee93` · [字段定义](../../DATASET.md)*
