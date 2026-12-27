# gptme/gptme-agent-template

⭐ 60 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/gptme/gptme-agent-template) · [官网](https://gptme.org) · 组织维护

**gptme Agent 工作区模板：创建带持久记忆的自主 Agent**

一个用于创建 gptme 持久化 Agent 的 git 仓库模板：仓库本身作为 Agent 的'大脑'，存放身份（ABOUT.md）、人格（SOUL.md）、架构说明、记忆、任务、日志与经验教训，全部纳入版本控制。通过 gptme CLI 的 gptme-agent create/fork 从模板生成工作区，gptme-agent doctor 做健康检查；默认以 gptme 为运行时，也内置 Claude Code 作为替代后端（共享同一 system prompt），并支持 systemd/launchd 定时自主运行。需先安装 git、python3、pipx、uv 与 gptme。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 身份/记忆/任务/教训以版本化仓库形式持久存在，'工作区即 Agent'
- 一个工作区支持多个运行时：gptme 原生、Claude Code 一级替代、Codex 手动兼容
- gptme-agent create/doctor 提供创建与工作区健康检查（22 项检查）
- systemd/launchd/tmux 定时自主运行与登录失效备援检查

## 适用场景

- 基于模板创建一个有独立身份与持久记忆的个人 AI Agent
- 让 Agent 在服务器上按计划自主执行任务
- 同一份 Agent 工作区在 gptme 与 Claude Code 之间切换运行

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: > This is a template for a gptme-based agent. See the agents documentation for more information about gptme agents a
> L150: **Your agent is the workspace, not the harness.** Identity, memory, tasks,
> L159: |**Harness / runtime**|Agent loop, tools, context loading, permissions|gptme, Claude Code, Codex, Grok Build|

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme-agent-template 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-12", "2026-12-25", "2026-12-27"]
    y-axis "stars" 57 --> 61
    line [58, 59, 60, 60]
```

2026-11-28 58 → 2026-12-27 60（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c2a491ce0f05` · [字段定义](../../DATASET.md)*
