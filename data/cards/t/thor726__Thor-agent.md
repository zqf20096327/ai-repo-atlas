# thor726/Thor-agent

⭐ 5 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/thor726/Thor-agent) · [官网](https://docs.thoragent.web.id) · 组织维护

**自托管终端 AI 助手：带学习循环、技能与消息网关**

面向自托管场景的终端优先 AI agent：内置学习循环，可在执行复杂任务后自动创建技能、在使用中改进技能，并通过定期提醒维护长期记忆与用户画像；支持 FTS5 会话检索与跨会话召回。提供完整 TUI、cron 定时任务、子代理并行，以及通过单一网关进程接入 Telegram/Discord/Slack/WhatsApp/Signal。可运行于本地、Docker、SSH、Modal 等多种终端后端，支持从 OpenClaw、Claude Code、Codex CLI、Cursor 导入设置与技能。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 学习循环：自动创建技能、使用中改进、代理自管的记忆机制
- 单一网关进程接入 Telegram/Discord/Slack/WhatsApp/Signal 并支持语音转写
- 六种内置终端后端（local/Docker/SSH/Modal/Daytona/Vercel Sandbox），支持 serverless 休眠
- 批量轨迹生成与压缩，用于训练工具调用模型

## 适用场景

- 在自己的 VPS 上运行常驻 AI 助手，通过 Telegram 随时对话
- 用自然语言设置每日报告、夜间备份等定时自动化任务
- 从 OpenClaw 或 Claude Code 等迁移现有配置、记忆与技能

## 场景标签

`AI 助手` `Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: **The self-improving AI agent by Thor Labs.** It's the only agent with a built-in learning loop — it creates skills
> L19:  Lives where you do Telegram, Discord, Slack, WhatsApp, Signal, and CLI — all from a single gateway process. Voice 
> L20:  A closed learning loop Agent-curated memory with periodic nudges. Autonomous skill creation after complex tasks. S

## 星数曲线

```mermaid
xychart-beta
    title "thor726/Thor-agent 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-21 5 → 2026-12-25 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4f0248b55a3a` · [字段定义](../../DATASET.md)*
