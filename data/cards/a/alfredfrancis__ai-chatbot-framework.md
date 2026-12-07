# alfredfrancis/ai-chatbot-framework

⭐ 2,190 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/alfredfrancis/ai-chatbot-framework) · 个人维护

**自托管团队 AI agent：每人一个私有助手与沙盒电脑**

自托管的 AI agent 平台，v2 版本由意图/实体 NLU 聊天机器人构建器重构为 agent 形态。每个用户获得独立 Docker 沙盒（含持久 workspace、资源限制、gVisor 隔离），agent 提供读写编辑与 bash 四个工具、子 agent 并行、context.md/memory.md 文件式记忆、Agent Skills 技能格式、MCP 应用连接（Linear/Notion/Jira 等）、定时任务与个人 app 生成。架构为无状态进程 + Caddy + PostgreSQL + Redis，支持水平扩展、Kubernetes Helm 部署、成员角色管理与月度预算限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每用户独立 Docker 沙盒，gVisor 隔离 + 出口防火墙
- 四个工具（read/write/edit/bash）的 agent 循环，支持 steering 与并行子 agent
- context.md/memory.md 文件记忆与 11 个内置 Agent Skills
- Agent Client Protocol over WebSocket 开放协议，编辑器与自有应用可接入

## 适用场景

- 团队自托管一个每人可用的 AI 助手，数据留在自己服务器
- 让 agent 连接 Linear/Notion/Jira 等应用执行日常任务
- 设置定时任务（如工作日每天 08:00 运行提示词）
- 按月预算控制每人的模型使用费用

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A self-hosted AI agent for everyone on your team.
> L32: - **Any model.** Claude by default; OpenAI, Kado (Managed Free), Ollama,
> L68: - **Built to scale.** Stateless app processes behind Caddy, with PostgreSQL and Redis. Add or remove

## 星数曲线

```mermaid
xychart-beta
    title "alfredfrancis/ai-chatbot-framework 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 2163 --> 2192
    line [2169, 2165, 2166, 2167, 2168, 2182, 2183, 2185, 2186, 2188, 2187, 2188, 2189, 2190, 2189, 2190]
```

2026-11-07 2,169 → 2026-12-07 2,190（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `4ddcbf4aeb5f` · [字段定义](../../DATASET.md)*
