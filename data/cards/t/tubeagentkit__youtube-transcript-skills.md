# tubeagentkit/youtube-transcript-skills

⭐ 41 · Shell · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tubeagentkit/youtube-transcript-skills) · [官网](https://getyoutubetranscript.com) · 组织维护

**给 AI agent 获取 YouTube 字幕/频道/播放列表数据的技能包**

以 Agent Skill 形式发布的技能包：教 Claude、Cursor、Antigravity、Windsurf、Cline、Codex 及 70+ 兼容 agent 运行时通过 getyoutubetrancript.com 公共 API 完成抓取视频字幕、站内/频道内搜索、解析频道句柄、浏览上传与 Shorts/直播/播放列表/帖子、获取视频详情与评论等任务。通过 npx skills 或 git clone 安装到 agent 技能目录；API 按次计费（1 credit/次，AI 转写另计），首次使用由 agent 引导获取 API key，无字幕视频可走 AI 语音转写。另提供 MCP server 与 REST API 版本，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套 API 覆盖字幕、搜索、频道、播放列表、视频详情与评论
- 无字幕视频支持 AI 语音转写（3 credits/分钟，最长 4 小时）
- 支持 70+ agent 运行时，另有 MCP server 与 REST API 形态
- API key 由 agent 引导获取并仅写入本地配置文件

## 适用场景

- 让 Claude/Cursor 等 agent 直接总结 YouTube 视频字幕
- 批量拉取播放列表或频道的完整上传历史做研究
- 在对话中搜索并梳理某个主题的热门视频

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: An Agent Skill that teaches Claude, Cursor, Antigravity, Windsurf, and any other Agent Skills-compatible tool how to
> L11: Works with Claude Code, Cursor, Antigravity, Windsurf, Cline, Codex, and 70+ other agent runtimes via skills.sh, an
> L95: All of these are documented in `SKILL.md` and wrapped by a bundled script in `scripts/`. Base URL: `https://getyout

## 星数曲线

```mermaid
xychart-beta
    title "tubeagentkit/youtube-transcript-skills 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-12-07"]
    y-axis "stars" 37 --> 81
    line [78, 44, 40, 41, 41]
```

2026-11-07 78 → 2026-12-07 41（-37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `67a31385c295` · [字段定义](../../DATASET.md)*
