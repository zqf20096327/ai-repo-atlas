# pizza-bot-app/pizza-bot

⭐ 594 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/pizza-bot-app/pizza-bot) · [官网](https://github.com/pizza-bot-app/pizza-bot/releases) · 组织维护

**本地优先的 AI 长任务收件箱：离开也能继续跑**

一个本地优先的收件箱式应用，用于启动、调度和追踪长时间运行的 AI agent 任务：任务在后台 checkpoint 化运行，完成后进入 Unread 队列，需人工决策的审批进入 Action 队列。同一体验覆盖 Electron 桌面端、浏览器与终端 CLI，均通过 HTTP/SSE 与 api-server 通信。支持通过 Settings 接入多家模型提供方，可扩展 MCP 服务器、Agent Skills 与插件；本地文件夹需显式授权访问。要求 Node.js 24+，Apache-2.0 许可，由 Amazon 开发并开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务 checkpoint 化，客户端断开后可恢复，支持 cron/webhook 触发
- Human-in-the-loop 审批队列（Unread/Action）与长期记忆
- 支持 Amazon Bedrock、Anthropic、Gemini、OpenAI、Ollama 等 20 家提供方
- 可扩展 MCP 服务器、Agent Skills 与插件，技能可替换内置同名项

## 适用场景

- 启动长耗时 agent 任务后离开，回来查看结果与待审批项
- 用 cron 或 webhook 在无会话打开时自动启动工作流
- 在本地显式授权文件夹的前提下让 agent 处理文件
- 通过插件连接 Gmail 与 Google Calendar 等外部服务

## 场景标签

`Agent 框架` `Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local-first inbox for long-running AI work.
> L43: - **Delegate to specialists.** Skills become tool-scoped subagents whose progress
> L45: - **Bring your model provider.** Amazon Bedrock, Anthropic, Google Gemini,

## 星数曲线

```mermaid
xychart-beta
    title "pizza-bot-app/pizza-bot 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 579 --> 595
    line [580, 581, 580, 581, 582, 583, 585, 586, 588, 590, 592, 594, 594]
```

2026-11-30 580 → 2026-12-29 594（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `43c99641cfad` · [字段定义](../../DATASET.md)*
