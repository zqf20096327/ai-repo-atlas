# anurmatov/phleet

⭐ 25 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/anurmatov/phleet) · [官网](https://phleet.org) · 个人维护

**自托管多智能体平台：Docker 容器里运行多个 AI agent 并协作**

在用户自己的机器上以 Docker 运行多个 AI agent：每个 agent 在独立容器中运行，可赋予角色、人格与工具，通过 Web Chat、Telegram 或 iOS 与其对话，多个 agent 可协同工作流并保留人工审批环节。架构上用 RabbitMQ 分发任务、Temporal 维护跨重启的工作流状态、Qdrant 支持跨会话记忆搜索，dashboard 可查看 agent 活动与 token 用量。通过订阅登录或本地模型服务接入模型，提供安装脚本、CLI 工具与 Windows 二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 独立容器运行，可自定义角色、人格、工具与计划任务
- Temporal 工作流状态跨重启保留，支持人工审批与自主交付两种模式
- 支持订阅登录（Claude/Codex/Gemini）或本地模型（Ollama/LM Studio），容器内完成 OAuth 刷新
- Telegram 群组接入与跨会话可搜索共享记忆

## 适用场景

- 搭建一组分工明确的 agent 处理预算分析、复习测验、行程规划等日常任务
- 在 Telegram 群里邀请 agent 参与对话或协作
- 让多个 agent 完成开发流程并等待人工审批合并
- 在本地机器上混合使用云端订阅与本地模型跑 agent

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L7: Phleet runs in Docker on your own machine. Use an existing **Claude, Codex or Gemini subscription**, connect **Ollam
> L56: Each agent runs in its own container with a persistent provider session and tools you grant. RabbitMQ delivers task

## 星数曲线

```mermaid
xychart-beta
    title "anurmatov/phleet 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-11-23 21 → 2026-12-22 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4cd5d216b05f` · [字段定义](../../DATASET.md)*
