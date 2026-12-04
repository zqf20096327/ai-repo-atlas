# alfredfrancis/ai-chatbot-framework

⭐ 2,190 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/alfredfrancis/ai-chatbot-framework) · 个人维护

**自托管团队 AI agent 平台：每人一个带私有沙箱电脑的助手**

自托管的 agent 应用（Version 2 由 intent/entity NLU 聊天机器人构建器重构而来）：每个用户获得一个 Docker 沙箱作为私有电脑，agent 通过 read/write/edit/bash 四个工具读写文件、运行代码、连接应用并执行定时任务。模型默认 Claude，可换用 OpenAI、Ollama、OpenRouter、vLLM、LiteLLM 等 LangChain chat provider，用户可自带 key。支持子 agent 并行、文件式记忆（context.md/memory.md）、Agent Skills 格式技能、MCP 应用连接（Linear/Notion/Jira 等一键配置）与 Agent Client Protocol WebSocket 协议。部署依赖 Docker、PostgreSQL 与 Caddy，多副本需 Redis；Kubernetes 提供 Helm chart。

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

- 每用户独立 Docker 沙箱（gVisor、非 root、egress 防火墙）与持久 /workspace
- 四个工具的 agent loop、并行工具调用、后台命令与 steering（工作中可插话）
- 文件式记忆 context.md/memory.md，后台任务定期从聊天更新记忆与技能
- MCP 应用连接与 Agent Client Protocol WebSocket 开放协议

## 适用场景

- 团队自托管，为每个成员提供可读写文件、跑代码的私人助手
- 让 agent 连接 Linear/Notion/Jira 等工具并执行定时任务
- 通过编辑器和自有应用经 WebSocket 协议接入同一 agent

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  A self-hosted AI agent for everyone on your team.
> L25: Most agent tools are built for developers. This one is built for people who just want work done: they type
> L32: - **Any model.** Claude by default; OpenAI, Ollama, OpenRouter, vLLM, LiteLLM or any other

## 星数曲线

```mermaid
xychart-beta
    title "alfredfrancis/ai-chatbot-framework 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2163 --> 2192
    line [2167, 2169, 2165, 2166, 2167, 2168, 2182, 2183, 2185, 2186, 2188, 2187, 2188, 2189, 2190, 2190]
```

2026-11-01 2,167 → 2026-12-04 2,190（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `3ef7eb008603` · [字段定义](../../DATASET.md)*
