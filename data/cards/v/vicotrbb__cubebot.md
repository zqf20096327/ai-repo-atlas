# vicotrbb/cubebot

⭐ 174 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/vicotrbb/cubebot) · [官网](https://cubebot.io) · 个人维护

**自托管持久化 AI Agent 团队平台：每个 Agent 带记忆与专属电脑**

Cubebot 是一个 Apache-2.0 的自托管平台，用于运行一支持久化 AI Agent 团队：每个 Agent 拥有独立名称、记忆、工作区与一台专属电脑（KVM 虚拟机或容器沙箱，可观看并接管其桌面）。Agent 的对话、记忆与工作区跨重启保留，空闲时整理记忆；支持房间与团队协作、任务编排、视频会议与语音通话、例程调度、可复用技能与知识库。安装脚本一条命令部署于笔记本、服务器或 Kubernetes（提供 Helm chart），数据留在用户硬件上，支持按 Agent 的授权、审批、预算与审计。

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

- 每个 Agent 一台真实电脑：KVM 虚拟机或容器沙箱，桌面可观看与接管
- 持久化对话、记忆与工作区，空闲时通过整理记忆演化个性
- 45 个原生连接器（GitHub、Slack、Notion 等）及任意 MCP 服务器
- OpenTelemetry 追踪、Prometheus 端点、按 Agent 的预算与审计日志

## 适用场景

- 在自己服务器上运行一支长期记忆的 AI Agent 团队
- 用任务编排器把一个目标拆分给多个 Agent 协作完成
- 观看并接管 Agent 的桌面来监督其实际操作
- 通过例程与 webhook 让 Agent 定时或事件触发执行工作

## 场景标签

`Agent 记忆` `多智能体` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L17: Cubebot is a self-hosted platform for a team of AI agents that live with you. Each agent has its own name, memory, 
> L29: - **It runs on your hardware, with your keys.** One command installs it on a laptop, a server or a Kubernetes clust
> L40: - **Any model.** Anthropic, OpenAI, Google Gemini, xAI Grok, OpenRouter, MiniMax, or your own Ollama, vLLM or other

## 星数曲线

```mermaid
xychart-beta
    title "vicotrbb/cubebot 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-19", "2026-12-30", "2027-01-01"]
    y-axis "stars" 173 --> 176
    line [174, 175, 174, 174]
```

2026-12-12 174 → 2027-01-01 174（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `df3906a74153` · [字段定义](../../DATASET.md)*
