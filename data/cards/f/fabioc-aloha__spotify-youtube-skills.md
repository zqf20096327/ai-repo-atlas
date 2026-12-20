# fabioc-aloha/spotify-youtube-skills

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/fabioc-aloha/spotify-youtube-skills) · 个人维护

**给 Claude 用户的 Spotify/YouTube 音乐技能包**

面向 Claude Agent Skills 主机提供的两个音乐技能与配套工具：spotify-api 技能可创建/管理播放列表、搜索、收藏、控制播放并生成封面图，已迁移至 Spotify 2026 年 2 月 API 规则；youtube-api 技能基于 YouTube Data API v3 检索视频与播放列表，OAuth 下可写入。另附 mirror_playlist.py 在两平台间做曲目匹配镜像，逐条报告 matched/ambiguous/unmatched 且不越过阈值猜测。需 Spotify 开发模式应用凭据、YouTube API key/OAuth 刷新令牌，Python 3.8+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- spotify-api 与 youtube-api 两个 Claude 技能，覆盖搜索、播放列表管理与播放控制
- mirror_playlist.py 跨平台曲目匹配，逐条标注 matched/ambiguous/unmatched
- 封面图生成含专门的 LLM 执行指南文档
- skill 脚手架/校验/打包三件套开发工具，供自建技能

## 适用场景

- 用自然语言让 Claude 创建和整理 Spotify 播放列表
- 把 Spotify 播放列表镜像到 YouTube 并人工复核歧义匹配
- 为喜欢的歌单生成封面图
- 参照示例与规范编写自己的 Agent Skill

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: # Spotify + YouTube Skills for Claude
> L9: Two Claude skills for music work, plus a tool that copies playlists between
> L101: |docs/skill-authoring.md|How to write your own skill, condensed|

## 星数曲线

```mermaid
xychart-beta
    title "fabioc-aloha/spotify-youtube-skills 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-20"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-07 18 → 2026-12-20 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `527e0305e7d9` · [字段定义](../../DATASET.md)*
