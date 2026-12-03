# pizza-bot-app/pizza-bot

⭐ 580 · TypeScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/pizza-bot-app/pizza-bot) · [官网](https://github.com/pizza-bot-app/pizza-bot/releases) · 组织维护

**给开发者的本地优先 AI 长任务收件箱**

本地优先的 AI 长时间任务管理工具：任务在客户端离开或断开后仍持续运行，完成的工作进入 Unread 队列，需要人工审批的决策进入 Action 队列。支持 cron/webhook 触发、检查点恢复、技能子代理委派、人审门控与本地文件夹显式授权。以 Electron 桌面、浏览器 Web 与终端 CLI 三种形态连接同一 api-server（Hono），图引擎基于 LangGraph，运行需 Node.js 24+。由 Amazon 开发，Apache 2.0 许可发布。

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

- 断开连接后代理仍继续运行，检查点恢复会话
- Unread/Action 双队列组织完成工作与待审批决策
- 支持 Bedrock/Anthropic/Gemini/OpenAI/Ollama 等多家模型接入
- MCP 服务器与 Agent Skills 插件扩展机制

## 适用场景

- 启动长时 AI 任务后离开，回来查看结果与待审批项
- 通过 cron 或 webhook 触发无人值守任务
- 按文件夹组织多线程 AI 工作并保留全局队列

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local-first inbox for long-running AI work.
> L99: A running api-server needs access to at least one model provider; HTTP clients
> L154: The production graph engine is isolated to `packages/runtime-langgraph`;

## 星数曲线

```mermaid
xychart-beta
    title "pizza-bot-app/pizza-bot 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03"]
    y-axis "stars" 577 --> 581
    line [578, 579, 580, 580]
```

2026-11-26 578 → 2026-12-03 580（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c2919a0a3e22` · [字段定义](../../DATASET.md)*
