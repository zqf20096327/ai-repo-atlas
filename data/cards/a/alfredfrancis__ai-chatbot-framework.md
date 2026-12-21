# alfredfrancis/ai-chatbot-framework

⭐ 2,189 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/alfredfrancis/ai-chatbot-framework) · 个人维护

**自托管团队 AI agent 平台：每人一个带沙盒电脑、文件与技能的助手**

自托管的多用户 AI agent 平台：每位成员获得一个专属助手，带持久工作区沙盒、文件、技能、应用连接（MCP）与定时任务。运行时支持多种 LangChain chat provider 并允许用户自带密钥；核心 agent loop 提供四个工具、子 agent 并行、文件记忆与 steering。部署路径为 Docker Compose，支持 Caddy 负载均衡水平扩展与 Kubernetes/Helm；生产部署需按文档准备 gVisor、防火墙等宿主设置。Version 2 由意图/实体 NLU 聊天机器人构建器重建为 agent，旧代码在 git 历史。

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

- 每用户一个 Docker 沙盒（持久 /workspace、资源限制、gVisor 隔离）
- 支持 Claude/OpenAI/Grok/Ollama/OpenRouter/vLLM/LiteLLM 等 LangChain chat provider
- 文件化记忆（context.md/memory.md）、Agent Skills 技能格式与 11 个内置技能
- Agent Client Protocol over WebSocket 开放协议， editors 与自建应用可接入

## 适用场景

- 为团队成员各自部署一个处理日常工作的 AI 助手
- 通过 MCP 连接 Linear/Notion/Jira/Stripe 等应用执行任务
- 定时运行提示词任务（如每个工作日 08:00）
- 管理团队预算、邀请成员并隔离各自数据

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  A self-hosted AI agent for everyone on your team.
> L25: Most agent tools are built for developers. This one is built for people who just want work done: they type
> L92: git clone https://github.com/alfredfrancis/ai-chatbot-framework.git

## 星数曲线

```mermaid
xychart-beta
    title "alfredfrancis/ai-chatbot-framework 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2186 --> 2191
    line [2187, 2188, 2189, 2190, 2189, 2190, 2189, 2190, 2188, 2189, 2190, 2189, 2189]
```

2026-11-22 2,187 → 2026-12-21 2,189（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7f7f4d01656c` · [字段定义](../../DATASET.md)*
