# olano-ai/olano

⭐ 22 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/olano-ai/olano) · [官网](https://docs.olano.ai/) · 组织维护 · 中文 README

**自托管 AI agent 团队运行时：记忆、工具、调度与仪表盘**

开源的 AI agent 运行时平台，在用户自己的机器或服务器上运行多个 agent：每个 agent 有独立的文件、记忆、指令与技能，支持任务委派、agent 间交接（hand-off）、定时任务和审批门控。仪表盘（React 单页应用）展示聊天、文件、记忆、调度器、连接与工具目录；提供 Telegram/Slack/Discord 等渠道适配器和 Android/iOS 手机应用。核心运行时 MIT 许可，Docker Compose 一键安装，另提供可选的 Olano Cloud 托管与模型额度服务。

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

- 每 agent 独立记忆文件、笔记 wiki 与工作区文档 RAG
- MCP 客户端/服务器与 A2A 客户端/服务器（官方 a2a-sdk）
- 按 agent 的 Docker 沙箱执行、审批门控与 PII/提示注入扫描
- Telegram、Slack、Discord、飞书、钉钉等多渠道适配

## 适用场景

- 在自己的服务器上托管一组可分工协作的 AI agent
- 让 agent 定时跑报表并通过聊天渠道交互与审批
- 给 agent 接入 Google/Slack/GitHub 等工具做研究、写稿与文件处理

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L29: Olano is a free, open-source platform for running AI agents on your own machine
> L194: |**Agents and tools**|One `agent.json5` per agent: model, prompt, tools, subagents, skills, channels, schedule, me
> L200: |**Interoperability**|MCP client (stdio and HTTP, OAuth, connection health loop); MCP server that exposes agents a

## 星数曲线

```mermaid
xychart-beta
    title "olano-ai/olano 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-10", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 23
    line [3, 4, 17, 18, 20, 21, 22, 22]
```

2026-11-27 3 → 2027-01-02 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `52d18e33d2bf` · [字段定义](../../DATASET.md)*
