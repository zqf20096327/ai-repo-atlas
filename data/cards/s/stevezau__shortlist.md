# stevezau/shortlist

⭐ 115 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/stevezau/shortlist) · [官网](https://shortlistapp.dev/) · 个人维护

**为 Plex 每个用户生成私人推荐行的 Docker 应用**

为 Plex 服务器上的每个账户生成个性化推荐行（Picked for You、Because you watched、季节/主题行等），基于各自的观看历史，通过标签和分享过滤器对其他用户隐藏。AI 为可选组件，可用于网页搜索和描述式主题行，也可经 Ollama 或 LM Studio 使用本地模型；无 AI 时仍可运行。单个 Docker 容器部署，支持 amd64/arm64 和 Unraid，需 Plex Pass 管理员账户与 TMDB API key。可通过 MCP 让 AI 助手管理，支持 Radarr/Overseerr 等请求联动。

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

- 六种推荐行，各带独立受众与排期，仅对对应账户可见
- 可无 AI 运行；AI 用于网页搜索找新片和一句话生成主题行
- 通过标签与分享过滤器实现按用户隔离，卸载时还原原始过滤器
- Dry-run 安全模式预览变更；AI 助手可经 MCP 管理

## 适用场景

- 家庭/朋友共用的 Plex 服务器给每人提供个性化推荐行
- 节假日自动上线圣诞、万圣节等季节性片单并在节后隐藏
- 把推荐中缺失的影片自动发给 Radarr/Overseerr 请求下载

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L44: - **AI (optional):** Claude, GPT, Gemini, or a local model through Ollama or LM Studio.
> L74: - Works without AI. Add a key for web search that finds new

## 星数曲线

```mermaid
xychart-beta
    title "stevezau/shortlist 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-07"]
    y-axis "stars" 103 --> 116
    line [104, 110, 111, 112, 113, 114, 112, 113, 114, 115, 115]
```

2026-11-07 104 → 2026-12-07 115（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d27349062bce` · [字段定义](../../DATASET.md)*
