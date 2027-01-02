# anak1n-twelf/rune-bots

⭐ 75 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/anak1n-twelf/rune-bots) · 个人维护

**把 OpenCode 代理变成侧栏常驻队友的插件**

OpenCode Desktop 插件，将已有 OpenCode 代理包装为带头像、持续聊天与记忆的“队友”机器人。机器人仍是普通 OpenCode 代理（会话、技能、权限不变），插件额外提供 12 种侧栏布局、Markdown 文件存储的长期记忆、基于 OpenCode Automations 的定时任务、60 个服务的 MCP 连接与分级权限、语音通话，以及可由机器人更新的“Fridge”卡片页。无独立运行时与数据库，语音通话与自动更新卡片需 Node.js 20/25 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Markdown 文件形式存储可读的长期记忆，来源标注（用户/聊天/其他机器人）
- 定时任务复用 OpenCode Automations，支持 cron 与子代理运行
- 60 个服务通过厂商 MCP 服务器接入，每个机器人独立访问级别（只读/询问/完全）
- 语音通话由 Fish Audio、OpenAI、ElevenLabs、Grok 提供语音，需自带密钥

## 适用场景

- 在 OpenCode 中维护一组分工协作的代理队友（调度、研究、文档、修 bug）
- 让代理定时巡检仓库 issue 或日历并主动汇报
- 通过语音与代理通话并在挂断后获得聊天记录与摘要

## 场景标签

`Agent 记忆` `语音 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L25: Bots turns OpenCode agents into persistent teammates. Each bot is still an OpenCode agent, with its own session, sk
> L29: It is a thin layer on purpose. Bots are agents, chats are sessions and routines are OpenCode Automations: there is 
> L145: Press the green phone and talk. The voice comes from **Fish Audio**, **OpenAI**, **ElevenLabs** or **Grok**, with 

## 星数曲线

```mermaid
xychart-beta
    title "anak1n-twelf/rune-bots 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 79
    line [12, 17, 18, 21, 25, 28, 31, 33, 31, 32, 38, 40, 45, 46, 48, 69, 73, 73]
```

2026-12-04 12 → 2027-01-02 73（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b995441dfcfa` · [字段定义](../../DATASET.md)*
