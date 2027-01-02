# anak1n-twelf/rune-bots

⭐ 73 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/anak1n-twelf/rune-bots) · 个人维护

**把 OpenCode agent 变成侧边栏数字队友的插件**

OpenCode Desktop 插件，将已有 agent 封装为带名字、动画头像、持续聊天与记忆的“队友”：每个 bot 仍是 OpenCode agent，拥有独立会话、技能与权限。刻意保持薄层设计，无第二运行时与数据库，记忆以纯 Markdown 文件存放；定时任务复用 OpenCode Automations。支持 bot 间互发消息（bots_ask）、语音通话（bots_call）、按服务逐 bot 设置访问级别的应用连接，界面提供英文与西班牙文。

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

- 无需第二运行时/调度器/数据库，复用 OpenCode 会话与 Automations
- 记忆以纯 Markdown 落盘，可查看、增删；学习来源可追溯（用户/聊天/其他 bot）
- 通过各厂商自有 MCP 服务器连接 60 个服务，默认无访问权限
- 语音通话支持 Fish Audio、OpenAI、ElevenLabs、Grok，通话记录与摘要回写聊天

## 适用场景

- 组建一个分工明确的小团队：主控 bot 分派任务、研究 bot 查文献、文档 bot 写作
- 定时巡检：让 bot 每天早上汇总待办或每隔数小时检查新 issue
- 与 agent 进行语音对话并在挂断后获得转录与摘要

## 场景标签

`科研工具` `AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L25: Bots turns OpenCode agents into persistent teammates. Each bot is still an OpenCode agent, with its own session, sk
> L29: It is a thin layer on purpose. Bots are agents, chats are sessions and routines are OpenCode Automations: there is 
> L18: opencode plugin add github:anak1n-twelf/rune-bots#main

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `916a3f6837e6` · [字段定义](../../DATASET.md)*
