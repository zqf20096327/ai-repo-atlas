# alfredfrancis/ai-chatbot-framework

⭐ 2,190 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/alfredfrancis/ai-chatbot-framework) · 个人维护

**自托管团队 AI 助手：每人一个带私有沙盒的 agent**

自托管的多用户 AI agent 平台（Version 2 由意图/实体 NLU 聊天机器人构建器重构而来）：为每个用户提供带持久 workspace 的 Docker 沙盒，agent 具备读写/编辑/bash 四类工具、子 agent 并行、纯文件记忆（context.md/memory.md）、Agent Skills 技能、MCP 应用连接（Linear/Notion/Jira 等）、定时任务与月度预算控制。后端由 PostgreSQL/Redis/Caddy 组成，支持 Docker Compose 水平扩展、Helm 部署 Kubernetes（沙盒以 pod 运行）。技术栈基于 LangChain 聊天 provider 抽象，用户可自带 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每用户一个隔离 Docker 沙盒（gVisor、非 root、egress 防火墙）
- agent loop 含 4 工具、并行调用、后台命令与 steering（工作中可继续输入）
- 纯文件记忆 context.md/memory.md 与 Agent Skills 技能格式（内置 11 个）
- MCP 应用连接：本地服务器跑在沙盒，远程走 OAuth

## 适用场景

- 给团队每名成员部署各自的 AI 助手并隔离数据
- 用定时任务每天定时跑提示词生成报告
- 通过 MCP 连接 Notion/Jira/Stripe 处理日常事务
- 自建带预算与角色管理的企业内部 chatbot

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  A self-hosted AI agent for everyone on your team.
> L25: Most agent tools are built for developers. This one is built for people who just want work done: they type
> L27: things. You run it on your own server, with the model of your choice, and every user's work stays in

## 星数曲线

```mermaid
xychart-beta
    title "alfredfrancis/ai-chatbot-framework 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2166 --> 2192
    line [2168, 2182, 2183, 2185, 2186, 2188, 2187, 2188, 2189, 2190, 2189, 2190, 2189, 2190, 2190]
```

2026-11-13 2,168 → 2026-12-12 2,190（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `253198058fb2` · [字段定义](../../DATASET.md)*
