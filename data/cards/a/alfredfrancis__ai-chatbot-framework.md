# alfredfrancis/ai-chatbot-framework

⭐ 2,189 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/alfredfrancis/ai-chatbot-framework) · 个人维护

**自托管团队 AI agent 平台：每人一个带私有沙盒与文件的助手**

自托管的多用户 agent 平台，前身是意图/实体 NLU 聊天机器人构建器，Version 2 重构为 agent。每个用户拥有独立 Docker 沙盒（持久 /workspace、资源限制、gVisor 隔离）、文件、技能、MCP 应用连接与定时任务。agent 循环含 read/write/edit/bash 四工具、子 agent 并行、context compaction、steering；记忆以 context.md/memory.md 文件维护。内置成员/角色管理、月度预算、邀请注册、水平扩展（Caddy+PostgreSQL+Redis）与 Kubernetes Helm 部署。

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

- 每用户独立沙盒容器（gVisor、非 root、egress 防火墙）
- 支持 Claude/OpenAI/Ollama/vLLM/LiteLLM 等 LangChain 聊天提供商，可自带 key
- Agent Skills 格式技能（内置 11 个）与本地/远程 MCP 应用连接
- Agent Client Protocol over WebSocket 开放协议，编辑器与应用可接入

## 适用场景

- 团队自托管 AI 助手，每人数据隔离在自己沙盒
- 通过 MCP 连接 Notion/Jira/Linear 等应用让 agent 代为操作
- 按 cron 提示词定时跑后台任务
- 为成员设置月度用量预算与角色管理

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A self-hosted AI agent for everyone on your team.
> L25: Most agent tools are built for developers. This one is built for people who just want work done: they type
> L33:  OpenRouter, vLLM, LiteLLM or any other LangChain chat provider. Users can

## 星数曲线

```mermaid
xychart-beta
    title "alfredfrancis/ai-chatbot-framework 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2163 --> 2192
    line [2169, 2165, 2166, 2167, 2168, 2182, 2183, 2185, 2186, 2188, 2187, 2188, 2189, 2190, 2189, 2189]
```

2026-11-06 2,169 → 2026-12-06 2,189（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c91f4442fce7` · [字段定义](../../DATASET.md)*
