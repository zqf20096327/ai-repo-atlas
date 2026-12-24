# vicotrbb/cubebot

⭐ 175 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/vicotrbb/cubebot) · [官网](https://cubebot.io) · 个人维护

**自托管的持久化 AI Agent 团队平台**

Cubebot 是一个自托管平台，用于运行一支持久化 AI Agent 队伍：每个 agent 拥有独立的名称、记忆、工作区和一台计算机（KVM 虚拟机或无 KVM 时的容器），跨重启与升级保留记忆。用户通过 Web 控制台或可安装应用以聊天工作区形式与之交互，可授予各 agent 工具与账户权限，并有审批、审计日志、按 agent 预算等控制机制。一条命令可装在笔记本、服务器或 Kubernetes 集群（提供 Helm chart），代码为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 配独立记忆、工作区与计算机（KVM 虚拟机或容器沙箱，可实时查看并接管桌面）
- 支持 Anthropic、OpenAI、Gemini、Grok、OpenRouter、MiniMax 或自建 Ollama/vLLM 等 OpenAI 兼容后端
- 45 个原生连接器（GitHub、Slack、Notion 等）及任意 MCP server
- 任务编排器可将描述的成果拆分给多个 agent/团队，支持例行任务与视频会议

## 适用场景

- 在自有服务器或笔记本上搭建持久化 AI agent 团队
- 让多个 agent 分工协作完成较大任务并审批敏感操作
- 为每个 agent 配置独立沙箱计算机，观看并接管其桌面操作

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: Cubebot is a self-hosted platform for a team of AI agents that live with you. Each agent has its own name, memory, 
> L29: - **It runs on your hardware, with your keys.** One command installs it on a laptop, a server or a Kubernetes clust
> L40: - **Any model.** Anthropic, OpenAI, Google Gemini, xAI Grok, OpenRouter, MiniMax, or your own Ollama, vLLM or other

## 星数曲线

```mermaid
xychart-beta
    title "vicotrbb/cubebot 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-19", "2026-12-24"]
    y-axis "stars" 173 --> 176
    line [174, 175, 175]
```

2026-12-12 174 → 2026-12-24 175（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4cba3c958f8c` · [字段定义](../../DATASET.md)*
