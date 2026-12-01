# tubeagentkit/youtube-transcript-skills

⭐ 41 · Shell · MIT · 推送 2026-11-24 · [GitHub](https://github.com/tubeagentkit/youtube-transcript-skills) · [官网](https://getyoutubetranscript.com) · 组织维护

**让 AI agent 获取 YouTube 字幕、搜索视频与浏览频道的技能包**

一个面向 Agent Skills 兼容工具的技能包，通过 getyoutubetranscript.com 公共 API 使 agent 能够抓取 YouTube 字幕、搜索视频与频道、解析频道句柄、浏览上传/Shorts/直播/播放列表/帖子、获取视频详情与评论。安装方式为 npx skills add、ClawHub 或 git clone 手动复制到技能目录；按次计费（注册赠 100 次免费额度），API key 由 agent 引导注册并写入本地配置文件。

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

- 通过 npx skills add / ClawHub / git clone 安装到 Claude Code、Cursor、Codex、OpenClaw 等 70+ agent 运行时
- 覆盖字幕获取（含 AI 语音转文字）、视频/频道/播放列表搜索、频道内搜索等 10 个端点
- agent 可引导完成 API key 注册，无需浏览器访问 dashboard
- 同一后端另提供 REST API 与 youtube-mcp MCP 服务器版本

## 适用场景

- 让 agent 总结指定 YouTube 视频内容并定位时间点
- 批量获取播放列表中所有视频的字幕
- 在对话中直接检索和浏览某频道的上传历史与 Shorts

## 场景标签

 · 领域:AI agent 工具/内容获取

## 证据(README 行号)

> L9: An Agent Skill that teaches Claude, Cursor, Antigravity, Windsurf, and any other Agent Skills-compatible tool how to
> L11: Works with Claude Code, Cursor, Antigravity, Windsurf, Cline, Codex, and 70+ other agent runtimes via skills.sh, an

## 星数曲线

```mermaid
xychart-beta
    title "tubeagentkit/youtube-transcript-skills 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-12-01"]
    y-axis "stars" 36 --> 85
    line [79, 80, 81, 78, 44, 40, 41, 41]
```

2026-10-29 79 → 2026-12-01 41（-38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6254af4c88ed` · [字段定义](../../DATASET.md)*
