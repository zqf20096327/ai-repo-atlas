# iuliandita/digarr

⭐ 352 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/iuliandita/digarr) · [官网](https://github.com/iuliandita/digarr#readme) · 个人维护

**自托管音乐发现工具：从收听历史找专辑并送入 Lidarr**

单容器运行的自托管音乐发现应用（TypeScript/Bun，内嵌 PGlite 数据库）。从 ListenBrainz、Last.fm、Spotify、媒体服务器等收听历史或情绪关键词出发，生成带评分的艺人/专辑建议，用户试听预览后批准或拒绝，再送入 Lidarr、slskd 或导出为播放列表。AI 推荐可自选 Anthropic/OpenAI/Gemini/Ollama 等提供商或本地模型，也可跳过仅靠收听来源。支持多用户、OIDC/SSO、15 种语言；不含下载器或完整播放器。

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

- Release Radar 追新发行、Library Gap-Fill 补缺失专辑等发现模式
- AI 提供商自选：Anthropic/OpenAI/Gemini/Ollama/OpenAI 兼容端点，可完全跳过
- 内嵌 PGlite 数据库，单 Docker 容器运行；Lidarr 可选
- 多用户实例：独立队列、审批策略、OIDC/SSO、15 种语言

## 适用场景

- 给 Lidarr 库自动发现并补充新艺人和缺失专辑
- 用本地模型生成音乐推荐，保持 AI 请求不出本机
- 从收听历史或情绪关键词生成播放列表并导出到媒体服务器
- 家庭/小组成员共享一个实例，各自审批自己的建议

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L42: |AI recommendations|Anthropic, OpenAI, Gemini, Ollama, OpenAI-compatible endpoints|
> L80: 1. Sign in, then choose Lidarr, Emby, or discovery-only in the setup wizard and configure your AI provider, or skip

## 星数曲线

```mermaid
xychart-beta
    title "iuliandita/digarr 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 335 --> 353
    line [336, 337, 338, 339, 340, 341, 342, 344, 347, 349, 350, 351, 352, 352]
```

2026-11-25 336 → 2026-12-24 352（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ca9028e210ad` · [字段定义](../../DATASET.md)*
