# tubeagentkit/youtube-transcript-skills

⭐ 44 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tubeagentkit/youtube-transcript-skills) · [官网](https://getyoutubetranscript.com/skills) · 组织维护

**让 AI agent 读取 YouTube 的技能：取字幕、搜索、看频道和播放列表**

一个 Agent Skill，装到 Claude Code、Cursor、Codex 等 agent 运行时后，用户可直接向 agent 发视频链接要求总结、引用或定位某句话，也可让 agent 搜索视频、浏览频道、遍历播放列表、读取评论与频道数据。数据来自 getyoutubetranscript.com 公共 API，按成功请求计费（1 credit/次），首次使用可由 agent 代为通过邮箱注册获取 API key。支持任意字幕语言、时间戳与批量请求。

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

- 支持 70+ agent 运行时，通过 skills.sh/ClawHub/Gemini 扩展/插件多种方式安装
- 覆盖字幕获取、视频/频道搜索、播放列表与评论读取等 20+ 任务
- 可由 agent 代为完成 API key 注册与保存，无需打开浏览器
- API 无字幕视频可用 AI 语音转文字生成字幕（按分钟计费）

## 适用场景

- 粘贴视频链接让 agent 总结内容或定位某个说法出现的时间点
- 批量获取整个播放列表中所有视频的字幕
- 让 agent 跟踪订阅频道的最新更新并生成每日摘要
- 研究某主题时让 agent 搜索并汇总多个视频

## 场景标签

 · 领域:AI agent 工具/内容数据获取

## 证据(README 行号)

> L9: An Agent Skill that lets your AI agent read YouTube. Paste a video link and ask for a summary, a quote, or the momen
> L21: Works with Claude Code, Cursor, Antigravity, Windsurf, Cline, Codex, and 70+ other agent runtimes via skills.sh, an
> L30: npx skills add tubeagentkit/youtube-transcript-skills --skill youtube-transcript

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `55d8f8799e5b` · [字段定义](../../DATASET.md)*
