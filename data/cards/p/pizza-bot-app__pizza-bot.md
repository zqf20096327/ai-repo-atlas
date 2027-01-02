# pizza-bot-app/pizza-bot

⭐ 594 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/pizza-bot-app/pizza-bot) · [官网](https://github.com/pizza-bot-app/pizza-bot/releases) · 组织维护

**AI 长时任务本地收件箱：委托后台运行，回来取结果**

本地优先的 AI 工作收件箱应用，在 Amazon 开发并以 Apache 2.0 开源。核心机制围绕异步：任务、图表、例行调度在 api-server 进程中持续运行，客户端断开不影响进度；结果进入 All 视图，需人工决策的事项进入 Waiting 视图。支持 Todo 指派给专家 agent、AI 生成可编辑工作流图表、cron/webhook 例程、跨会话共享记忆、human-in-the-loop 审批。提供 Electron 桌面端、浏览器 Web 端与终端 CLI 三种客户端，均通过 HTTP/SSE 连接 api-server；运行需至少配置一个模型 provider。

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

- 客户端断开后 agent 任务持续运行，仅 api-server 需保持运行
- 自定义专家 agent（各自模型、工具、技能），可作为子 agent 委派
- AI 起草工作流图表：工具/模型/决策/人工步骤，可并行与列表循环
- 支持 Amazon Bedrock、Anthropic、Gemini、OpenAI、Ollama 及 OpenAI 兼容网关

## 适用场景

- 启动耗时任务后离开，回来查看已完成结果与待决策事项
- 把待办事项指派给带定期检查点的后台 agent
- 用例行调度和 webhook 无窗口自动运行会话或工作流
- 审批 agent 的敏感操作后再让其继续执行

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local-first inbox for long-running AI work.
> L25: Pizza Bot web app: the All inbox with an expense approval graph waiting for a decision, an open Lisbon team offsite
> L32: Pizza Bot was developed at Amazon and is released under the Apache 2.0 license.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d0dd8082a62c` · [字段定义](../../DATASET.md)*
