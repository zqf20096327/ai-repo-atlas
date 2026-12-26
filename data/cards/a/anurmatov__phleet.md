# anurmatov/phleet

⭐ 25 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/anurmatov/phleet) · [官网](https://phleet.org) · 个人维护

**自托管多智能体平台：用 Docker 运行各司其职的 AI agent 团队**

以 Docker 容器运行多个 AI agent 的自托管平台：每个 agent 可配置角色、个性、工具、记忆与日程，通过 Web Chat、Telegram 群组或 iOS 应用交互，多个 agent 可协作完成任务并支持人工审批或自主执行。架构上每个 agent 独立容器运行，RabbitMQ 分发任务，Temporal 维护跨重启的工作流状态，提供仪表盘、工作流可视化编辑器、按 agent 的 token 用量与成本统计。Claude/Codex/Gemini 通过订阅 OAuth 登录（容器内完成，每 30 分钟刷新），订阅套餐限额照常生效；也可接入本地模型服务器。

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

- 每个 agent 独立容器运行，角色/工具/记忆可自定
- Temporal 保存工作流状态，含等待人工审批的决策
- 容器内 OAuth 登录 Claude/Codex/Gemini，每 30 分钟自动刷新
- iOS 应用经 Tailscale/Cloudflare Tunnel 直连自有服务器，不经第三方云

## 适用场景

- 给自己配一个预算分析、学习测验或行程规划的专属 agent
- 在 Telegram 群里邀请 agent 参与家庭问答或协作
- 让一个 agent 写代码、另一个 agent 审查并在合并前等人批准
- 在本地机器上混合使用订阅模型与本地模型驱动多个 agent

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run your own team of AI agents.** Give each agent a role, a personality and the tools it needs. Talk to them direc
> L56: Each agent runs in its own container with a persistent provider session and tools you grant. RabbitMQ delivers task
> L69: |Local models|Ollama with Claude or Codex, or LM Studio with Codex|

## 星数曲线

```mermaid
xychart-beta
    title "anurmatov/phleet 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-26"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-11-27 21 → 2026-12-26 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `18d355e03251` · [字段定义](../../DATASET.md)*
