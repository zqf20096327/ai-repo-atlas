# pizza-bot-app/pizza-bot

⭐ 588 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/pizza-bot-app/pizza-bot) · [官网](https://github.com/pizza-bot-app/pizza-bot/releases) · 组织维护

**本地优先的 AI 长任务收件箱：任务后台运行、审批待办**

一款本地优先的桌面/网页/CLI 应用，用于发起和调度长时运行的 AI agent 任务：离开后任务继续执行，完成结果进入 Unread 队列，需要人工决策的审批请求进入 Action 队列。支持检查点恢复、cron/webhook 触发、技能子代理委派、长期记忆与本地文件夹显式授权。由 Amazon 开发并开源，Electron 桌面端提供安装包，后端可容器化部署，需 Node.js 24+，运行时需配置至少一个模型 provider。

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

- 任务检查点化，客户端断开后可恢复，仅 api-server 需保持运行
- 多 provider 支持：Amazon Bedrock、Anthropic、Gemini、OpenAI、Ollama 及 OpenAI 兼容网关
- Human-in-the-loop 审批队列、MCP 服务器与 Agent Skills 插件扩展机制
- 本地优先：默认绑定 127.0.0.1，文件夹访问需显式授权

## 适用场景

- 发起耗时 AI 任务后离开，回来在收件箱查看结果
- 对高风险操作设置人工审批关卡
- 用 cron 或 webhook 在无会话时自动启动任务
- 通过 MCP 服务器和技能扩展 agent 能力

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local-first inbox for long-running AI work.
> L45: - **Bring your model provider.** Amazon Bedrock, Anthropic, Google Gemini,
> L99: A running api-server needs at least one model provider; HTTP clients do not.

## 星数曲线

```mermaid
xychart-beta
    title "pizza-bot-app/pizza-bot 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 577 --> 589
    line [578, 579, 580, 581, 580, 581, 582, 583, 585, 586, 588, 588]
```

2026-11-26 578 → 2026-12-21 588（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2aca929fa2b7` · [字段定义](../../DATASET.md)*
