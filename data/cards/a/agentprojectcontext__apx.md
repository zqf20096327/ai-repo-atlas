# agentprojectcontext/apx

⭐ 42 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/agentprojectcontext/apx) · [官网](https://apxagent.app/) · 组织维护

**本地自托管的多智能体团队运行时：多渠道对话与任务协作**

在用户自己机器上运行的开源 AI 代理平台：一个 super-agent 通过应用、Telegram、WhatsApp、Discord、Slack 等渠道回答用户，按项目组织带角色与分工的 agent 团队，代理间相互委派，并提供任务板、定时例程、可被 agent 驱动的内嵌浏览器与小组件。支持接入用户自有的模型计划或 API，也可本地运行；提供桌面端、Web 面板、Android 应用与服务器部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- super-agent 多渠道应答（Telegram/WhatsApp/Discord/Slack/iMessage）
- 按项目组织 agent 团队，带角色、委派与任务板
- 内嵌浏览器与 computer tools，agent 可被观察地操作
- 支持自有模型、Claude Code 与 Codex 会话及 MCP 服务器

## 适用场景

- 在消息应用上与自己的 agent 团队对话并分派任务
- 为每个项目维护一组可委派协作的 agent
- 在服务器（VPS/homelab）上自托管并通过手机配对使用

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  APX is an open-source home for your own team of AI agents, running on your machine.
> L41: - **Bring your models.** Your ChatGPT plan, Claude, Gemini, OpenAI-compatible APIs or local models; Claude Code and
> L155: apps/core          the daemon: owns all state; HTTP + WS protocol, agents, threads, browser, channels

## 星数曲线

```mermaid
xychart-beta
    title "agentprojectcontext/apx 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 27 --> 43
    line [28, 33, 34, 35, 36, 37, 40, 41, 42, 42]
```

2026-11-06 28 → 2026-12-06 42（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ea131d1544e2` · [字段定义](../../DATASET.md)*
