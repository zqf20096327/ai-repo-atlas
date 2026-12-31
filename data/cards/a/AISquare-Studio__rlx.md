# AISquare-Studio/rlx

⭐ 34 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AISquare-Studio/rlx) · [官网](https://gorlx.ai/) · 组织维护

**给开发者的 AI 编码 agent 管理器：管 Claude Code 与 Codex 车队**

rlx 是运行于终端的 AI 编码 agent 管理工具：用户向 manager 用自然语言下达目标，由它规划并启动 Claude Code 或 Codex 的 coder/tester/reviewer agent，agent 以真实 tmux 会话运行。关键机制包括多账号用量管理与限额自动切换（支持 Kimi Code、Amazon Bedrock 通道）、跨会话记忆（写入 Claude Code hooks）、board 唤醒策略与全量 CLI 命令。它自身不写代码不推送，PR 须人工在 GitHub 批准且 CI 通过才合并。数据本地存储于 ~/.rlx 的 SQLite，无自有云服务；支持 macOS/Linux/WSL2，Windows 经 WSL2 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言下达目标，manager 自动编排 coder/tester/reviewer agent
- 多账号用量管理：用量达限自动切换账号并续接会话
- 跨会话记忆通过 agent hooks 注入每个新会话
- 所有界面功能均有对应 CLI 命令并支持 --json

## 适用场景

- 同时管理多个项目里的 Claude Code/Codex 会话
- 多个账号轮换以延续编码任务不中断
- 让 manager 规划目标并拆分给多个 agent 协作
- 在仓库中独立使用跨会话记忆功能

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: rlx is a manager for your AI coding agents: Claude Code and Codex.
> L19: - **Talk to the manager; it does the rest.** Tell it the goal in plain words.
> L29: - **Local-first.** Your memory, boards and fleet live in a SQLite store under

## 星数曲线

```mermaid
xychart-beta
    title "AISquare-Studio/rlx 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 35
    line [19, 28, 30, 32, 33, 34, 34]
```

2026-12-13 19 → 2026-12-31 34（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d5516b6d20d0` · [字段定义](../../DATASET.md)*
