# tubeagentkit/youtube-transcript-skills

⭐ 42 · Shell · MIT · 推送 2026-12-14 · [GitHub](https://github.com/tubeagentkit/youtube-transcript-skills) · [官网](https://getyoutubetranscript.com) · 组织维护

**面向 AI agent 的 YouTube 转录与频道检索技能**

一个 Agent Skill 包，通过 getyoutubetranscript.com 公共 API 为 Claude Code、Cursor、Codex、OpenClaw 等 agent 运行时提供 YouTube 能力：抓取视频转录（含时间戳、翻译、无字幕时的 AI 语音转写）、搜索视频与频道、解析频道句柄、浏览上传/Shorts/直播/播放列表/帖子、读取频道统计与评论等。API 按成功请求计费（1 credit/次，AI 转写按视频分钟计费），首次使用由 agent 引导注册并保存 API key 到本地文件。另以 REST API 和 MCP 服务器形式提供同一后端。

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

- 覆盖转录、搜索、频道/播放列表浏览、评论读取等 10+ 端点
- 无字幕视频可用 AI 语音转写生成转录（按视频分钟计费）
- Agent 引导注册流程：邮件验证码获取 API key，无需浏览器
- 兼容 skills.sh 生态的 70+ agent 运行时与 OpenClaw/ClawHub

## 适用场景

- 让 AI agent 直接读取并总结 YouTube 视频内容
- 在对话中检索某个主题的相关视频并批量抓取转录
- 追踪频道的订阅与播放量增长数据
- 无需 Google YouTube Data API 配额即可访问 YouTube 数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: An Agent Skill that teaches Claude, Cursor, Antigravity, Windsurf, and any other Agent Skills-compatible tool how to
> L11: Works with Claude Code, Cursor, Antigravity, Windsurf, Cline, Codex, and 70+ other agent runtimes via skills.sh, an

## 星数曲线

```mermaid
xychart-beta
    title "tubeagentkit/youtube-transcript-skills 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-17", "2026-12-19"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-11-20 41 → 2026-12-19 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0d21a99397c0` · [字段定义](../../DATASET.md)*
