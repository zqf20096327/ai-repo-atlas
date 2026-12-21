# vicotrbb/cubebot

⭐ 175 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/vicotrbb/cubebot) · [官网](https://cubebot.io) · 个人维护

**自托管持久 AI Agent 平台：每个 Agent 配独立记忆、工作区与虚拟机**

自托管的 AI Agent 团队平台：每个 Agent 拥有终身唯一的会话、记忆与工作区，跨重启与升级保留，并具备空闲时整理记忆的机制。每个 Agent 运行在 KVM 虚拟机或容器沙箱中，带可观看、可接管的桌面。控制台提供房间、团队、任务编排、视频会议与语音、例程调度、技能库与知识库、45 个原生连接器及任意 MCP 服务器，并有按 Agent 的授权、审批、密码保险库、审计日志、预算与 S3 备份。一条命令安装在笔记本、服务器或 Kubernetes 集群，Apache-2.0 许可；编排器经 Docker socket 启动 Agent，等于持有宿主机 root 权限。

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

- 每个 Agent 持久会话与记忆，空闲时自动整理记忆
- Agent 沙箱为 KVM 虚拟机或容器，桌面可观看与接管
- 支持 Anthropic、OpenAI、Gemini、Grok、OpenRouter、MiniMax 及自有 Ollama/vLLM 等兼容后端
- 45 个原生连接器加任意 MCP 服务器，OpenTelemetry 可观测性

## 适用场景

- 在自己的服务器上运行一支长期记忆的 Agent 团队
- 通过任务编排器把大目标拆分给多个 Agent 协作
- 让 Agent 在沙箱桌面里操作浏览器和终端完成实际工作
- 用例程与日历让 Agent 定时或按事件自动执行任务

## 场景标签

`Agent 记忆` `多智能体` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L17: Cubebot is a self-hosted platform for a team of AI agents that live with you. Each agent has its own name, memory, 
> L29: - **It runs on your hardware, with your keys.** One command installs it on a laptop, a server or a Kubernetes clust
> L40: - **Any model.** Anthropic, OpenAI, Google Gemini, xAI Grok, OpenRouter, MiniMax, or your own Ollama, vLLM or other

## 星数曲线

```mermaid
xychart-beta
    title "vicotrbb/cubebot 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-19", "2026-12-21"]
    y-axis "stars" 173 --> 176
    line [174, 175, 175]
```

2026-12-12 174 → 2026-12-21 175（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cb9558cc0553` · [字段定义](../../DATASET.md)*
