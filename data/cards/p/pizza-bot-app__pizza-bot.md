# pizza-bot-app/pizza-bot

⭐ 594 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/pizza-bot-app/pizza-bot) · [官网](https://github.com/pizza-bot-app/pizza-bot/releases) · 组织维护

**给需要异步委托 AI 任务的用户的本地收件箱**

本地优先的 AI 工作收件箱：发起或定时任务后可离开，回到 Inbox 查看完成结果与待决策项。提供会话管理（Waiting/All 视图、文件夹、暂停）、Todo 委托给后台 agent、cron/webhook 例程、可审查编辑的工作流图、共享记忆与 human-in-the-loop 审批。架构为 api-server 加 Electron 桌面、浏览器、CLI 三种客户端，经 HTTP/SSE 通信。支持 macOS/Windows/Linux，需 Node.js 24 以上从源码运行，各平台提供安装包。由 Amazon 开发，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面、Web、CLI 三种客户端共享同一 api-server，断开连接后任务继续运行
- 接入 Bedrock、Anthropic、Gemini、OpenAI、Ollama 及多个 OpenAI 兼容网关
- 描述工作流即可起草含工具、模型、决策、人工步骤的图，可并行与按项重复
- 默认无主目录访问，需在设置中显式授权文件夹

## 适用场景

- 把待办事项委托给后台 agent，回来后查看结果与提问
- 用 cron 或 webhook 定时启动会话或工作流
- 需要人工审批关键操作的长时 agent 任务
- 本地接入自有模型 provider 运行 agent

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local-first inbox for long-running AI work.
> L27: Agents keep working when you navigate away or disconnect; only the api-server
> L54: - **Bring your model provider.** Amazon Bedrock, Anthropic, Google Gemini,

## 星数曲线

```mermaid
xychart-beta
    title "pizza-bot-app/pizza-bot 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 579 --> 595
    line [580, 581, 580, 581, 582, 583, 585, 586, 588, 590, 592, 594, 594]
```

2026-12-03 580 → 2027-01-02 594（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5a76fca80041` · [字段定义](../../DATASET.md)*
