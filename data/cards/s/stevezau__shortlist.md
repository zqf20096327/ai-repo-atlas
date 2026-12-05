# stevezau/shortlist

⭐ 115 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/stevezau/shortlist) · [官网](https://shortlistapp.dev/) · 个人维护

**为 Plex 每个用户生成私人推荐行的媒体服务器工具**

从服务器内每位用户各自的观看历史与媒体库内容生成个性化推荐行（Picked for You、Because you watched、节日/主题行等），通过标签与分享过滤器将行只展示给目标用户，服务器主人无法在首页看到他人推荐行。以单个 Docker 容器运行，支持 amd64/arm64 与 Unraid，需 Plex Pass 与免费 TMDB API key；AI 可选（Claude/GPT/Gemini 或本地模型），并支持通过 MCP 由 AI 助手管理。卸载可恢复原始分享过滤器。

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

- 六类推荐行，每行可设独立受众与排期
- 按账号隔离显示，其他账号的分享过滤器隐藏行标签
- 可选 AI 与网络搜索（Claude/GPT/Gemini/Ollama/LM Studio）
- safe mode 预览变更不写入 Plex，支持 Radarr/Sonarr/Overseerr 自动请求

## 适用场景

- 给家庭 Plex 服务器的每个成员生成各自的推荐行
- 节日季自动上线 Halloween/Christmas 等季节性推荐
- 缺片时自动提交给 Radarr/Sonarr/Overseerr 请求下载

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L12:  One Docker container. AI optional.
> L39: - **AI (optional):** Claude, GPT, Gemini, or a local model through Ollama or LM Studio.

## 星数曲线

```mermaid
xychart-beta
    title "stevezau/shortlist 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 103 --> 116
    line [106, 104, 110, 111, 112, 113, 114, 112, 113, 114, 115, 115]
```

2026-11-02 106 → 2026-12-05 115（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1eb63333062a` · [字段定义](../../DATASET.md)*
