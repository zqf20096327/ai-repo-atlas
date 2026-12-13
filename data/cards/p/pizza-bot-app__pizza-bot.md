# pizza-bot-app/pizza-bot

⭐ 582 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/pizza-bot-app/pizza-bot) · [官网](https://github.com/pizza-bot-app/pizza-bot/releases) · 组织维护

**给开发者的本地优先 AI 长任务收件箱，异步运行与审批**

一款本地优先的收件箱式桌面应用，用于启动、调度和跟踪长时间运行的 AI 任务：任务在离开会话或断开连接后继续运行，完成的工作进入 Unread 队列，需要人工决策的审批请求进入 Action 队列。支持 Electron 桌面、浏览器与终端 CLI 三种前端，均通过 HTTP/SSE 连接 api-server；带检查点恢复、cron/webhook 触发、MCP 服务器与 Agent Skills 扩展、本地文件夹显式授权。需 Node.js 24+，api-server 须配置至少一个模型提供商。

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

- Unread/Action 双队列管理异步 AI 任务与人工审批
- 检查点运行可跨客户端断连恢复，支持 cron/webhook 触发
- 支持 Amazon Bedrock、Anthropic、Gemini、Ollama 等 14 个提供商
- MCP 服务器与 Agent Skills/插件扩展机制

## 适用场景

- 发起长时 AI 任务后离开，回来查看结果与待审批项
- 在桌面收件箱中集中管理多个 AI agent 会话
- 通过 Skills 将任务委派给工具范围内的子 agent

## 场景标签

 · 领域:AI 工作流/Agent 基础设施

## 证据(README 行号)

> L5:  A local-first inbox for long-running AI work.
> L27: Agents keep working when you navigate away or disconnect; only the api-server
> L141: apps/        api-server (Hono) | cli | desktop-shell (Electron) | web (React)

## 星数曲线

```mermaid
xychart-beta
    title "pizza-bot-app/pizza-bot 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13"]
    y-axis "stars" 577 --> 583
    line [578, 579, 580, 581, 580, 581, 582]
```

2026-11-26 578 → 2026-12-13 582（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `50cd73d415ce` · [字段定义](../../DATASET.md)*
