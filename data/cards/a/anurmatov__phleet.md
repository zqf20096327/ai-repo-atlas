# anurmatov/phleet

⭐ 26 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/anurmatov/phleet) · [官网](https://phleet.org) · 个人维护

**自托管多 agent 编排平台：在 Docker 中运行并管理你的 AI agent 团队**

自托管的多 agent 平台：每个 agent 以独立容器运行，赋予角色、个性与工具，通过 Web Chat、Telegram 或 iOS 应用交互，多个 agent 可协作执行工作流。底层以 Temporal 持久化工作流状态、RabbitMQ 分发任务、Qdrant 提供跨会话可搜索记忆；支持订阅账号 OAuth 登入（容器内每 30 分钟刷新）、本地模型接入、MCP 工具授权、人工审批或自主投递模式。依赖 Docker 24+ 与 Compose v2，MIT 许可。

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

- 每个 agent 独立容器运行，支持角色定义与多 agent 协作工作流
- 订阅账号容器内 OAuth 登入并自动刷新（Claude/Codex/Gemini），或接 Ollama/LM Studio
- Temporal 持久化工作流状态，含等待人工审批的决策
- 提供仪表盘、定时任务、跨会话记忆搜索与 per-agent 用量统计

## 适用场景

- 在自己的机器上托管一组有不同角色的日常助手（预算、学习、行程）
- 通过 Telegram 群邀请 agent 参与、或让多个 agent 协作完成开发任务
- 需要人工审批节点的多步骤 agent 工作流编排

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: Phleet runs in Docker on your own machine. Use an existing **Claude, Codex or Gemini subscription**, connect **Ollam
> L62: Each agent runs in its own container with a persistent provider session and tools you grant. RabbitMQ delivers task

## 星数曲线

```mermaid
xychart-beta
    title "anurmatov/phleet 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-27", "2026-12-29"]
    y-axis "stars" 20 --> 27
    line [21, 22, 23, 24, 25, 26, 26]
```

2026-11-30 21 → 2026-12-29 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e37bfbe5abc9` · [字段定义](../../DATASET.md)*
