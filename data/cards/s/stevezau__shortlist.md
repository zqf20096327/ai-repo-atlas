# stevezau/shortlist

⭐ 125 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/stevezau/shortlist) · [官网](https://shortlistapp.dev/) · 个人维护

**为每个 Plex 用户生成私有个性化推荐行的自托管工具**

面向 Plex 媒体服务器的自托管推荐工具：基于每个用户自己的观看历史与库内容生成 Picked for You、Because you watched、节日/主题行等七类推荐行，通过共享过滤器对其他用户隐藏。以单个 Docker 容器运行，需要 Plex Pass、TMDB API key；AI（Claude/GPT/Gemini/本地模型）为可选项，无 AI 也可工作。可对接 Radarr/Sonarr/Overseerr 发起补片请求，并提供仪表盘与 dry-run 安全模式。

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

- 七类推荐行，按用户与时间表独立配置，他人不可见
- AI 可选：支持 Claude、GPT、Gemini 及 Ollama/LM Studio 本地模型
- 卸载可还原原始共享过滤器，仅改动 shortlist_* 集合
- AI 助手可经 MCP 查看或管理 Shortlist，敏感变更需人工批准

## 适用场景

- 家庭 Plex 服务器给每个成员展示专属推荐
- 自动生成万圣节/圣诞等节日主题推荐行
- 推荐里缺的片子自动发给 Radarr/Sonarr 补充

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L17:  One Docker container. AI optional.
> L44: - **AI (optional):** Claude, GPT, Gemini, or a local model through Ollama or LM Studio.

## 星数曲线

```mermaid
xychart-beta
    title "stevezau/shortlist 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 111 --> 126
    line [114, 112, 113, 114, 115, 116, 118, 120, 121, 122, 125]
```

2026-11-24 114 → 2026-12-23 125（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `698a6c02a9bf` · [字段定义](../../DATASET.md)*
