# olano-ai/olano

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/olano-ai/olano) · [官网](https://docs.olano.ai/) · 组织维护

**自托管 AI agent 团队运行时：内存、工具、调度与仪表盘**

MIT 许可的开源平台，用于在自己的机器或服务器上运行一组 AI agent：每个 agent 通过 agent.json5 配置模型、提示词、工具、子代理、技能、频道与调度，具备文件工作区、记忆（MEMORY.md、RAG、记忆图谱）、定时任务与自治级别。推荐以 Docker Compose 一键安装（runtime、dashboard、Postgres 三个容器），也可从源码运行（Python 3.11+ 与 uv）。模型采用自带 API key 方式接入多家供应商，另提供可选的 Olano Cloud 托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 agent 一个 agent.json5 定义模型、工具、技能、调度与安全设置
- MCP 客户端/服务端、A2A 与 ACP 互操作（基于 a2a-sdk）
- 多平台频道适配（Telegram/Slack/Discord/飞书/钉钉/企业微信等）及 OpenAI 兼容 HTTP API
- per-agent Docker 沙箱、审批门控、PII 扫描与提示注入检测

## 适用场景

- 在自有服务器上运行可定时执行任务的 AI agent 团队
- 通过 Telegram/Slack 等聊天渠道与 agent 交互并审批其操作
- 让 agent 研究主题、对比供应商并保存 Markdown 报告
- 用 Agent Father 助手创建可互相委派工作的专业化 agent

## 场景标签

`Agent 框架` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Olano is a free, open-source platform for running AI agents on your own machine
> L96: |**olano**|The app and runtime: dashboard, tools, memory, scheduling and agent execution. Start here.|
> L116: |**Interoperability**|MCP client (stdio and HTTP, OAuth, connection health loop); MCP server that exposes agents a

## 星数曲线

```mermaid
xychart-beta
    title "olano-ai/olano 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-10", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 22
    line [3, 4, 17, 18, 20, 21, 21]
```

2026-11-27 3 → 2026-12-24 21（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `304790a34aa6` · [字段定义](../../DATASET.md)*
