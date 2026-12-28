# anurmatov/phleet

⭐ 26 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/anurmatov/phleet) · [官网](https://phleet.org) · 个人维护

**让个人用户用 Docker 在本地运行自己的多智能体 AI 团队**

Phleet 以 Docker 容器运行多个 AI agent，每个 agent 有独立角色、工具授权与持久会话，用户通过 Web Chat、Telegram 群组或 iOS 应用与之交互，并可让多个 agent 协作完成工作流。任务经 RabbitMQ 分发，Temporal 持久化工作流状态（含等待人工审批的决策），支持跨会话的可检索共享记忆、定时任务与可视化工作流编辑器。安装依赖 Docker/Compose，配置、历史与记忆默认存储在本地 ~/.phleet/。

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

- 每个 agent 独立容器运行，工具与内存按角色授权
- Temporal 工作流支持重启后恢复状态与人工审批
- 支持 Claude/Codex/Gemini 订阅登录或本地 Ollama/LM Studio
- Telegram、Web Chat、iOS 三种交互入口

## 适用场景

- 让多个 agent 分工协作完成开发任务并人工审批合并
- 在 Telegram 群里部署一个承担特定角色的机器人
- 定时运行 recurring 任务与多步骤工作流

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run your own team of AI agents.** Give each agent a role, a personality and the tools it needs. Talk to them direc
> L56: Each agent runs in its own container with a persistent provider session and tools you grant. RabbitMQ delivers task

## 星数曲线

```mermaid
xychart-beta
    title "anurmatov/phleet 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-27", "2026-12-28"]
    y-axis "stars" 20 --> 27
    line [21, 22, 23, 24, 25, 26, 26]
```

2026-11-29 21 → 2026-12-28 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7c64f1387ff8` · [字段定义](../../DATASET.md)*
