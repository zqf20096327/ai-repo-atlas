# pizza-bot-app/pizza-bot

⭐ 588 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/pizza-bot-app/pizza-bot) · [官网](https://github.com/pizza-bot-app/pizza-bot/releases) · 组织维护

**本地优先的 AI 长任务收件箱：离开后任务继续跑**

面向需要委托 AI agent 执行长时任务的本地桌面应用：发起或定时任务后可离开，完成后进入 Unread 队列，需人工审批的决策进入 Action 队列。核心机制包括 checkpoint 断点续跑（客户端断开不中断）、cron/webhook 触发、Skills 派生的工具受限子 agent、human-in-the-loop 审批、本地文件夹显式授权。桌面端为 Electron，同一后端经 HTTP/SSE 供浏览器与 CLI 使用；api-server 绑定 127.0.0.1，需 Node.js 24+，须配置至少一个模型 provider。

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

- checkpointed 运行在客户端断开后继续，支持 cron/webhook 触发
- 内置 Unread/Action 双队列：完成工作与待审批决策分区
- 支持 MCP 服务器、Agent Skills 与插件扩展
- 本地优先：api-server 默认绑 127.0.0.1，文件夹访问需显式授权

## 适用场景

- 委托 agent 跑长任务后离开，回来查看结果并处理审批
- 组织多个 agent 会话线程并保持全局队列可见
- 通过 Skills 将任务派发给工具受限的子 agent

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local-first inbox for long-running AI work.
> L27: Agents keep working when you navigate away or disconnect; only the api-server
> L45: - **Bring your model provider.** Amazon Bedrock, Anthropic, Google Gemini,

## 星数曲线

```mermaid
xychart-beta
    title "pizza-bot-app/pizza-bot 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 577 --> 589
    line [578, 579, 580, 581, 580, 581, 582, 583, 585, 586, 588, 588]
```

2026-11-26 578 → 2026-12-24 588（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0e68930fabdd` · [字段定义](../../DATASET.md)*
