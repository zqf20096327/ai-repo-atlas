# rlaope/deepseek-bot

⭐ 306 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/rlaope/deepseek-bot) · 个人维护 · 中文 README

**带跨会话记忆的终端与聊天渠道 agent 网关**

DeepSeek Harness 的插件：安装后通过 `dsh` 命令在终端获得常驻 agent，并可接入 Slack、Discord、Telegram，在会话线程中被 @ 时回复。提供跨重启的持久会话与记忆机制（SOUL.md、MEMORY.md、每日情景笔记、/dream 整理与实体召回索引）、对话内审批的危险命令机制、Seatbelt 沙箱隔离，以及 slash 命令、webhook、语音转录等。默认使用 DeepSeek API，也可选 OpenAI 兼容端点；仅支持 macOS + Node.js 22+，依赖 DeepSeek Harness 应用与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端 TUI 与 Slack/Discord/Telegram 多渠道接入，mention 即回复
- 跨重启的持久会话与多层记忆文件（SOUL/USER/MEMORY/每日笔记）及实体召回索引
- 破坏性命令需对话内 Allow/Deny 审批，命令在 Seatbelt 沙箱运行
- 支持 MCP 工具、slash 命令与语音转录

## 适用场景

- 在终端用一个命令与带记忆的 agent 持续对话
- 在 Slack/Discord/Telegram 群组里让 agent 在线程中回答
- 让 agent 生成 docx/xlsx/pptx 文档并读取链接与图片
- 需要危险操作人工审批的受限 agent 运行环境

## 场景标签

`聊天机器人` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agentic memory &amp; gateway for DeepSeek Harness. Install once, then just type `dsh`.**
> L13: One always-on agent that remembers across conversations, in your terminal, Slack, Discord and Telegram.
> L40:  Slack, Discord and Telegram: mention it and it answers in the thread, 👀 then progress then the end mark.

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/deepseek-bot 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 225 --> 313
    line [232, 233, 234, 255, 263, 265, 267, 279, 296, 298, 299, 300, 301, 302, 304, 305, 306, 306]
```

2026-11-24 232 → 2026-12-23 306（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `22624c09dac0` · [字段定义](../../DATASET.md)*
