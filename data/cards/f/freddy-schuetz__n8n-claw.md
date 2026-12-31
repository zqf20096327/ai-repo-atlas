# freddy-schuetz/n8n-claw

⭐ 566 · Shell · 推送 2026-12-30 · [GitHub](https://github.com/freddy-schuetz/n8n-claw) · [官网](https://n8n-claw.com) · 个人维护

**基于 n8n 自托管的个人 AI 助手，经 Telegram/MCP 交互**

以 n8n + PostgreSQL + Claude 为基础的全自托管 AI agent，通过 Telegram 或 HTTP Webhook 与用户对话。机制上提供混合检索长期记忆（语义+全文+实体匹配经 RRF 融合、时间衰减）、知识图谱、任务管理与主动提醒、专家子 agent 委派（内置 3 个、目录 100+）、按需构建 MCP 工具、SearXNG 网页搜索与 Crawl4AI 网页读取、Chromium 浏览器自动化（含交互式 2FA）。提供 setup.sh 一键安装，要求 Linux VPS、Telegram Bot Token 与 LLM API Key；MCP 触发有 5 分钟超时且仅支持文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索长期记忆与知识图谱，自动追踪人物/公司/事件
- MCP Skills 按需安装或自然语言构建新 API 集成
- 浏览器自动化支持交互式 2FA（经 Telegram 回传验证码）
- Webhook API 与 Instance-Level MCP Server 供外部系统接入

## 适用场景

- 在 Telegram 里用自然语言管理任务、提醒与日程
- 让 agent 定时执行搜索、邮件检查等循环动作
- 从 Slack/Teams/自建应用经 HTTP API 调用同一个 agent
- 在 Claude Desktop/Cursor 等 MCP 客户端中直接对话该 agent

## 场景标签

`AI 助手` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: # n8n-claw — Self-Hosted AI Agent
> L5: A fully self-hosted AI agent built on n8n + PostgreSQL + Claude. Talks to you via Telegram or HTTP API (Slack, Teams
> L26: - **Expert agents** — delegate complex tasks to specialized sub-agents (3 included, 100+ available from agent catal

## 星数曲线

```mermaid
xychart-beta
    title "freddy-schuetz/n8n-claw 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-31"]
    y-axis "stars" 564 --> 567
    line [565, 566, 565, 566, 566]
```

2026-12-02 565 → 2026-12-31 566（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e4947eee4525` · [字段定义](../../DATASET.md)*
