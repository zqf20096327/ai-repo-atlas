# alfredfrancis/ai-chatbot-framework

⭐ 2,188 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/alfredfrancis/ai-chatbot-framework) · 个人维护

**自托管团队 AI 助手：每人一个带沙盒电脑的 agent**

自托管的多用户 agent 平台（原为意图/实体 NLU 聊天机器人构建器，Version 2 重建为 agent）。每个用户获得一个持久化 Docker 沙盒（/workspace、资源限制、无 Linux capabilities），agent 具备读写/编辑/bash 四个工具、子 agent 并行、文件记忆（context.md/memory.md）、Agent Skills 技能、MCP 应用连接、定时任务与月度预算；通过 Caddy/PostgreSQL/Redis 扩展，沙盒经 gVisor 隔离。提供 Docker Compose、Helm Chart 与源码运行方式。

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

- 每用户独立 Docker 沙盒，gVisor 隔离与出口防火墙
- 子 agent 并行拆分任务，文件形式记忆每轮自动更新
- MCP 应用连接：Linear/Notion/Jira/Sentry/Stripe 一键接入
- 支持月度预算、角色管理、邀请注册与 Kubernetes 扩展

## 适用场景

- 团队自托管一个每人可用的 AI 助手，数据留在自己服务器
- 让 agent 读取文件、跑代码并连接 Linear/Notion 等应用
- 按计划定时运行后台任务（如每个工作日 08:00）
- 按人头设置月度模型预算并统一管理成员账户

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  A self-hosted AI agent for everyone on your team.
> L6:  Each person gets an assistant with its own private computer, files, skills, app connections and scheduled tasks.
> L38: - **A private computer per user.** One Docker sandbox with a persistent `/workspace`, resource limits and

## 星数曲线

```mermaid
xychart-beta
    title "alfredfrancis/ai-chatbot-framework 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2186 --> 2191
    line [2187, 2188, 2189, 2190, 2189, 2190, 2189, 2190, 2188, 2189, 2190, 2189, 2188, 2188]
```

2026-11-24 2,187 → 2026-12-23 2,188（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ca68bfb2adbb` · [字段定义](../../DATASET.md)*
