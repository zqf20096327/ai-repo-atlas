# stevezau/shortlist

⭐ 129 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/stevezau/shortlist) · [官网](https://shortlistapp.dev/) · 个人维护

**Plex 服务器自托管个性化推荐行工具，每人生成专属片单**

自托管的 Plex 附属应用，为服务器上每个账号在其 Plex 主屏生成个人专属推荐行（Picked for You、Because you watched、 seasonal 行等），基于各人观看历史，互不可见。可通过接入 AI（API key、已有订阅、OpenRouter 或本地模型）用一句话生成新片单行、回答服务器相关问题；也支持无 AI 运行。通过 Watchlist 请求影片并转交 Radarr/Sonarr/Overseerr，还可定期发送邮件推荐。以单个 Docker 容器分发，MIT 许可。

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

- 按账号生成互不可见的个性化推荐行
- 接入 AI 后可用一句话生成片单行（如"两小时内的慢节奏劫案片"）
- Watchlist 点播经管理员批准后转交 Radarr/Sonarr/Overseerr
- 安全模式与 dry-run：预览变更而不写入 Plex，仅改动自建集合

## 适用场景

- 家庭 Plex 服务器为每个成员生成各自的推荐行
- 让亲友通过 Watchlist 点片并自动下载
- 用自然语言让 AI 生成主题片单

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L14:  Free, self-hosted, one Docker container. Works without AI.
> L74: - It works with Plex only, not Jellyfin or Emby.
> L75: - You can connect Claude, GPT or Gemini with an API key, a plan you already have such as ChatGPT or Claude, OpenRou

## 星数曲线

```mermaid
xychart-beta
    title "stevezau/shortlist 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 113 --> 130
    line [114, 115, 116, 118, 120, 121, 122, 125, 126, 128, 129]
```

2026-12-03 114 → 2027-01-01 129（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `449b81d9c68d` · [字段定义](../../DATASET.md)*
