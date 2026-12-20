# pizza-bot-app/pizza-bot

⭐ 588 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/pizza-bot-app/pizza-bot) · [官网](https://github.com/pizza-bot-app/pizza-bot/releases) · 组织维护

**本地优先的长期 AI 任务收件箱：异步委派、审批、回来收结果**

一个本地优先的桌面/浏览器/CLI 应用，用于启动或调度长时间运行的 AI agent 任务：任务在用户离开后继续运行，完成结果进入 Unread 队列，需人工决策的审批请求进入 Action 队列。带检查点恢复、cron/webhook 触发、MCP 服务器与 Agent Skills/插件扩展、本地文件夹显式授权。桌面端为 Electron 安装包，后端 api-server 需 Node.js 24+，需自行配置至少一个模型供应商。由 Amazon 开发并以 Apache 2.0 开源。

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

- 异步任务队列：Unread 收结果、Action 收审批请求，检查点在断连后可恢复
- 支持 Amazon Bedrock、Anthropic、Google Gemini、OpenAI、Ollama 等 15 个模型供应商配置
- 通过 MCP 服务器、Agent Skills 与插件扩展，Skills 转为工具受限的子代理
- 本地优先：api-server 默认绑定 127.0.0.1，本地文件夹需显式授权读写

## 适用场景

- 启动长时 AI 任务后离开，回来在收件箱查看完成结果
- 对敏感操作设置人工审批关卡后再执行
- 用 cron 或 webhook 在无会话状态下触发 agent 工作
- 通过 Skills 把任务委派给专门的子代理并跟踪进度

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local-first inbox for long-running AI work.
> L45: - **Bring your model provider.** Amazon Bedrock, Anthropic, Google Gemini,
> L143: packages/    core | runtime-langgraph | inference-providers | plugin-api | plugin-sdk | storage | logging

## 星数曲线

```mermaid
xychart-beta
    title "pizza-bot-app/pizza-bot 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 577 --> 589
    line [578, 579, 580, 581, 580, 581, 582, 583, 585, 586, 588, 588]
```

2026-11-26 578 → 2026-12-20 588（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `f034a4ae435e` · [字段定义](../../DATASET.md)*
