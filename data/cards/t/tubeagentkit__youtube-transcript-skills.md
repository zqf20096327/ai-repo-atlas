# tubeagentkit/youtube-transcript-skills

⭐ 44 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tubeagentkit/youtube-transcript-skills) · [官网](https://getyoutubetranscript.com/skills) · 组织维护

**让 AI agent 读取 YouTube 的转录/搜索技能包**

一个 Agent Skill，安装到 Claude Code、Cursor、Codex、OpenClaw 等支持 skills.sh 协议的 agent 运行时后，使 agent 能获取 YouTube 视频转录（多语言字幕、可选时间戳）、搜索视频、浏览频道与播放列表、读取评论和视频统计。数据来自 getyoutubetranscript.com 公共 API，按成功请求计费（1 credit/次，AI 转录 3 credits/分钟），首次使用时 agent 可引导用户经邮箱完成 API key 注册。另有配套 MCP 服务器版本与 REST API 形态。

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

- 获取任意字幕语言的转录，支持时间戳与机器翻译对齐
- 无字幕视频可用 AI 语音转文字生成转录（最长 4 小时）
- 覆盖搜索、频道统计、播放列表、批量转录（单次至 100 视频）等 10 余个 API 端点
- 经 skills.sh 兼容 70+ agent 运行时，也提供 ClawHub 安装途径

## 适用场景

- 贴一个视频链接让 agent 总结内容或引用原话
- 定位某个词在某视频中被说出的时间点
- 批量拉取整个播放列表的转录做主题研究
- 跟踪频道的订阅与播放量变化

## 场景标签

 · 领域:AI agent 工具/内容获取

## 证据(README 行号)

> L9: An Agent Skill that lets your AI agent read YouTube. Paste a video link and ask for a summary, a quote, or the momen
> L21: Works with Claude Code, Cursor, Antigravity, Windsurf, Cline, Codex, and 70+ other agent runtimes via skills.sh, an
> L119: All of these are documented in `SKILL.md` and wrapped by a bundled script in `scripts/`. Base URL: `https://getyou

## 星数曲线

```mermaid
xychart-beta
    title "tubeagentkit/youtube-transcript-skills 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 40 --> 45
    line [41, 42, 43, 44, 44]
```

2026-12-03 41 → 2027-01-01 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `46d51bc3346d` · [字段定义](../../DATASET.md)*
