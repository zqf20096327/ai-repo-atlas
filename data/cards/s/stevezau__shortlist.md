# stevezau/shortlist

⭐ 128 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/stevezau/shortlist) · [官网](https://shortlistapp.dev/) · 个人维护

**为 Plex 服务器每位用户生成个性化影片推荐行的自托管服务**

自托管的 Plex 推荐行服务：基于各用户的观看历史为其生成 Picked for You、Because you watched X 等行，写入 Plex 主页，用户之间互不可见。可选接入 AI 后支持用一句话生成行、回答关于服务器的提问。需 Docker、较新版本 Plex Media Server、服务器主账号 Plex Pass 与 TMDB API key；仅支持 Plex，不含 Windows 安装包。带安全模式（dry run）、安装卸载可回滚、只改动自己创建的集合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按用户观看历史生成个性化行，用户间互不可见
- 可选接入 AI（Claude/GPT/Gemini API、OpenRouter 或本地模型）生成行与答疑
- 安全模式 dry run 只预览不写入 Plex，卸载可还原共享过滤器
- 提供 MCP 接口，可由 Claude 类助手管理，敏感变更需人工批准

## 适用场景

- 给家庭 Plex 服务器每位成员生成专属推荐行
- 用一句自然语言描述生成一个影片集合行
- 通过 Watchlist 请求并经管理员批准后由 Radarr/Sonarr 自动下载
- 让 AI 助手通过 MCP 管理服务器推荐行

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L14:  Free, self-hosted, one Docker container. Works without AI.
> L73: - You can connect Claude, GPT or Gemini with an API key, a plan you already have such as ChatGPT or Claude, OpenRou

## 星数曲线

```mermaid
xychart-beta
    title "stevezau/shortlist 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 113 --> 129
    line [114, 115, 116, 118, 120, 121, 122, 125, 126, 128, 128]
```

2026-12-02 114 → 2026-12-31 128（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `09a732bddc7c` · [字段定义](../../DATASET.md)*
