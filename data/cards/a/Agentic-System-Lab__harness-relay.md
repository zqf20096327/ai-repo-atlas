# Agentic-System-Lab/harness-relay

⭐ 78 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护 · 中文 README

**AI-native 用户的本地多 coding agent 团队协作工作台**

本地运行的桌面应用（macOS/Windows/Linux），将 Claude Code、Codex、Grok、Antigravity、Copilot、Muse Code 等六款官方 CLI 与 OpenCode、Goose、Cline、OpenHands、Pi 五款开源 coding agent 汇聚在同一工作区。lead agent 按任务挑选或设计团队（角色、模型、轮次顺序），消息汇入单一聊天流；支持角色画像、团队检查、长期记忆、自动化任务、并行 git worktree、审批与密钥隔离。代理以用户自有登录与 API key 运行，超出权限的操作需人工批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 汇聚六款官方 CLI 与五款开源 coding agent，可自定义接入 ACP 兼容 harness
- lead agent 自动组队、审查回复、写模板与自动化
- 每个工作目录转为 git 仓库，并行模式各 agent 独立 worktree
- 按聊天的权限分级、审批卡片与沙箱化密钥管理

## 适用场景

- 把发布拆成多子任务项目让多个 agent 并行推进
- 让 lead agent 组队做深度研究并给出带来源的回答
- 在自己的 vLLM 服务器模型上做合同审阅等本地化任务
- 用团队检查与 lead review 校验账目、SQL 等产出

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: Harness Relay in 83 seconds: a local AI team workspace built for AI-native users, powered by the AI CLIs you use. T
> L13: **Built for AI-native users.** A local workspace where the real **Anthropic Claude Code, OpenAI Codex, xAI Grok, Go
> L15: For each task or question, a lead agent picks a team from your templates (or adapts one, or designs a new one); the

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 44 --> 81
    line [47, 48, 52, 53, 56, 57, 58, 63, 65, 66, 69, 70, 73, 74, 75, 76, 77, 78]
```

2026-12-01 47 → 2026-12-30 78（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ff687d29b55b` · [字段定义](../../DATASET.md)*
