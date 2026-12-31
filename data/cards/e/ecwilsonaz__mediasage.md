# ecwilsonaz/mediasage

⭐ 151 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ecwilsonaz/mediasage) · 个人维护

**自托管 Plex/Jellyfin AI 歌单生成器，只推荐你拥有的曲目**

MediaSage 是一个自托管 Web 应用，读取 Plex 或 Jellyfin 音乐库，结合 LLM 生成歌单与专辑推荐。核心机制是"先过滤后生成"：AI 只能看到用户库内的曲目，因此每条建议都可直接播放。库数据同步到本地 SQLite 缓存，过滤、计数在本地完成；支持按提示词或种子歌曲生成，可定时自动刷新歌单。需要 Docker、媒体服务器凭据及至少一个 AI 提供商的 API key，本地模型支持标记为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Filter-First 机制：AI 仅在用户库内选曲，无缺失曲目
- 支持 Gemini/Claude/OpenAI 及 Ollama 本地模型（实验性）
- 库同步至本地 SQLite，生成前实时显示曲目计数
- 歌单定时刷新、Plex 设备直接播放、多 NAS 平台部署模板

## 适用场景

- 用自然语言为本地音乐库生成可直接播放的歌单
- 基于一首种子歌曲扩展发现同风格的曲目
- 每天或每周自动刷新指定歌单
- 在群晖/Unraid/TrueNAS 上自托管部署

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L7: **AI-powered playlists and album recommendations for Plex and Jellyfin—using only music you actually own.**
> L9: MediaSage is a self-hosted web app that creates playlists and recommends albums by combining LLM intelligence with y
> L124: ### Multi-Provider Support

## 星数曲线

```mermaid
xychart-beta
    title "ecwilsonaz/mediasage 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-31"]
    y-axis "stars" 143 --> 152
    line [144, 146, 147, 148, 149, 150, 151]
```

2026-12-02 144 → 2026-12-31 151（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3fabd8a095f1` · [字段定义](../../DATASET.md)*
