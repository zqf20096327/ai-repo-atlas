# willdady/platypus

⭐ 138 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/willdady/platypus) · [官网](https://platypus.chat) · 组织维护

**自托管 AI Agent 平台：团队在自有设施运行全天候 Agent**

开源全栈应用（TypeScript monorepo，MIT 许可），用于构建会推理、调用工具、在服务端持续运行的 AI Agent。用户自带模型（托管、代理或本地硬件），平台提供 Agent/Skill/子 Agent 体系、内置工具集、MCP 连接、A2A 端点、每工作区隔离的沙箱、后台记忆抽取、看板、Artifacts、触发器与多租户边界。通过 Docker 安装脚本或 clone 部署，需 Linux/macOS/WSL 与 Docker Compose v2；登录仅邮箱密码，无 SSO。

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

- Agents/Skills/子 Agent：一次配置模型与工具，按需加载技能并委托
- MCP 一级支持与 A2A 端点：每个客户端令牌，对话保留为普通 Chat
- Triggers 按 cron、一次性或工作区事件在服务端运行 Agent
- 插件 SDK 在不 fork 前提下扩展工具集、沙箱与搜索后端

## 适用场景

- 内网数据不出基础设施的团队 Agent 部署
- 让 Agent 定时或响应看板事件持续工作
- 通过 A2A 协议把 Agent 暴露给外部代理与聊天平台

## 场景标签

`多智能体` `AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Platypus is an open-source, full-stack application for building AI Agents that reason, use tools, and keep working 
> L44: - **🌐 Provider Agnostic:** Powered by the Vercel AI SDK — OpenAI, Anthropic, Google, Bedrock, and OpenRouter, plus 
> L85: - **`apps/frontend`**: A responsive web interface built with Next.js, ShadCN, and Tailwind. It uses the AI SDK for 

## 星数曲线

```mermaid
xychart-beta
    title "willdady/platypus 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 132 --> 139
    line [133, 134, 135, 136, 137, 138]
```

2026-12-02 133 → 2026-12-31 138（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eff173225d94` · [字段定义](../../DATASET.md)*
