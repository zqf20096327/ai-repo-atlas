# pirus99/magic-lists-ai-curator

⭐ 16 · JavaScript · 推送 2026-12-06 · [GitHub](https://github.com/pirus99/magic-lists-ai-curator) · 个人维护

**为自托管 Navidrome/Jellyfin 音乐库生成 AI 策展歌单的工具**

面向自托管音乐服务器用户的歌单生成工具：基于库中已有元数据（不做全库扫描）构建五种歌单——This Is (Artist)、Artist Radio、Song Radio、Genre Mix、Re-Discover，并支持按歌单定时刷新、排队刷新避免触发 AI 提供商限流、多库选择与歌单编辑。通过 Docker Compose 或独立容器运行，与 Navidrome/Jellyfin 同网络部署，暴露 REST API 及 Swagger/redoc 文档。README 声明部分功能（Jellyfin 客户端、相似度检查、大曲库支持等）仍测试不足。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种歌单类型与按歌单的定时自动刷新
- 支持 Navidrome 与 Jellyfin 双后端，各自独立数据库
- 排队逐个刷新以避免 AI 提供商限流
- 提供 REST API 与 Swagger/redoc 交互文档

## 适用场景

- 为我的 Navidrome 音乐库自动生成并定期刷新个性化歌单
- 在 Jellyfin 上按流派和年份筛选生成混合歌单
- 让久未播放的收藏通过 Re-Discover 歌单重新出现

## 场景标签

 · 领域:自托管媒体/音乐工具

## 证据(README 行号)

> L3: **AI-assisted playlists for your own music library.**
> L100: |⭐ **Recommended setup**|Google AI Studio — `AI_PROVIDER=google`, `AI_MODEL=gemini-3.1-flash-lite`, `DESCRIPTION_A

## 星数曲线

```mermaid
xychart-beta
    title "pirus99/magic-lists-ai-curator 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-30"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-01 15 → 2026-12-30 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ab6e082b9eb7` · [字段定义](../../DATASET.md)*
