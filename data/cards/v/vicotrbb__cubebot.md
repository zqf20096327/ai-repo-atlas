# vicotrbb/cubebot

⭐ 174 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/vicotrbb/cubebot) · [官网](https://cubebot.io) · 个人维护

**自托管持久化 AI agent 团队平台：每个 agent 有独立记忆与电脑**

自托管的 AI agent 团队平台，以聊天工作区形式的 Web 控制台与可安装应用交互。每个 agent 拥有持久记忆、工作区与一台独立计算机（KVM 虚拟机或容器，可观看并接管桌面），重启与升级后状态保留，空闲时整理记忆。支持房间/团队/任务编排、视频会议与语音、日程例程、技能知识库、45 个原生连接器及任意 MCP 服务器，带审批、审计日志、预算与 S3 备份等管控机制。通过一条命令或 Helm chart 安装，需 Docker，Apache-2.0 许可。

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

- 每个 agent 配独立 KVM 虚拟机或容器沙盒，可观看并接管桌面
- 持久记忆/工作区跨重启保留，空闲 agent 整理记忆并留下唤醒点
- 45 个原生连接器（GitHub/Slack/Notion 等）加任意 MCP 服务器
- 按 agent 配置模型与推理力度，权限审批、审计与预算控制

## 适用场景

- 在自有服务器或 Kubernetes 集群上运行长期记忆的 agent 团队
- 通过房间、团队与任务编排让多个 agent 协作完成目标
- 给 agent 一台带桌面的沙盒电脑执行浏览器/终端任务
- 用例程与 webhook 触发定时或事件驱动的 agent 工作

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: Cubebot is a self-hosted platform for a team of AI agents that live with you. Each agent has its own name, memory, 
> L29: - **It runs on your hardware, with your keys.** One command installs it on a laptop, a server or a Kubernetes clust
> L40: - **Any model.** Anthropic, OpenAI, Google Gemini, xAI Grok, OpenRouter, MiniMax, or your own Ollama, vLLM or other

## 星数曲线

```mermaid
xychart-beta
    title "vicotrbb/cubebot 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-13"]
    y-axis "stars" 173 --> 175
    line [174, 174]
```

2026-12-12 174 → 2026-12-13 174（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `928425da5116` · [字段定义](../../DATASET.md)*
