# stevezau/shortlist

⭐ 126 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/stevezau/shortlist) · [官网](https://shortlistapp.dev/) · 个人维护

**为 Plex 服务器每个用户生成私有个性化推荐行的自托管工具**

基于每个 Plex 用户的观看历史和媒体库内容，在其 Plex 主页生成私有推荐行（Picked for You、Because you watched、节日主题行等），其他用户不可见。通过 Docker 容器运行，内置相似度计算在本地完成，AI（Claude/GPT/Gemini 或本地模型）为可选增强，用于 AI agent 行和主题行。需要 Plex Pass、TMDB API key，支持与 Radarr/Sonarr/Overseerr 等联动，通过 MCP 供 AI 助手管理。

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

- 按用户观看历史生成每人独立的推荐行，行间互不可见
- 相似度计算在本地服务器完成，无需 AI 也可工作
- 可选接入 Claude/GPT/Gemini/Ollama/LM Studio 作为增强
- 通过 shortlist_* 标签管理自有集合，卸载时还原原有限制过滤器
- Safe mode 可预览变更而不写入 Plex

## 适用场景

- 给 Plex 家庭服务器每位成员主页加个性化推荐行
- 节假日自动上线/下线季节性主题推荐
- 让 AI 根据一句话描述从本地媒体库生成主题片单
- 将缺失影片自动提交给 Radarr/Overseerr 下载

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L14:  Personal recommendation rows for everyone on your Plex server, built from each person's own
> L31: Shortlist builds rows for each person from their watch history and what's in your library: Picked for You,
> L72: - AI agent rows: say what you want, and the AI looks things up and makes a new list from your library.

## 星数曲线

```mermaid
xychart-beta
    title "stevezau/shortlist 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-28"]
    y-axis "stars" 112 --> 127
    line [113, 114, 115, 116, 118, 120, 121, 122, 125, 126, 126]
```

2026-11-29 113 → 2026-12-28 126（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b9f8895b1108` · [字段定义](../../DATASET.md)*
