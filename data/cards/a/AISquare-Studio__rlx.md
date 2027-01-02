# AISquare-Studio/rlx

⭐ 34 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AISquare-Studio/rlx) · [官网](https://gorlx.ai/) · 组织维护

**管理 Claude Code 与 Codex 编码 agent 的指挥器**

rlx 是 AI 编码 agent 的管理器：用户向 manager 用自然语言下达目标，它规划任务并启动 coder、tester、reviewer 等 Claude Code 或 Codex 会话，直到目标完成；本身不写代码、不推送，PR 须经人工在 GitHub 批准且 CI 全绿才合并。支持按账户用量自动迁移 agent（五小时/周限额）、跨会话记忆（存于本地 SQLite）、TUI 直接进入 agent 真实会话、SSH 远程接入与全量 CLI 命令。需 macOS/Linux/WSL2、tmux 3.2+ 及 Claude Code 或 Codex 本体。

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

- 自然语言目标驱动：自动启动 coder/tester/reviewer 并持续推进
- 账户限额管理：agent 触顶自动迁移到有余量的账户并续跑
- 跨会话记忆：偏好与项目约定写入每个新会话，本地 SQLite 存储
- PR 合并需人工批准且 CI 全绿，manager 本身不写代码不推送

## 适用场景

- 同时跑多个 AI 编码 agent 并按账户额度自动调度
- 把一个开发目标交给 manager，由它组织编码、测试与评审
- 让项目约定与个人偏好在每次新会话自动生效

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: rlx is a manager for your AI coding agents: Claude Code and Codex.
> L19: - **Talk to the manager; it does the rest.** Tell it the goal in plain words.
> L20:  It plans the work, starts the coders, testers and reviewers, and keeps going

## 星数曲线

```mermaid
xychart-beta
    title "AISquare-Studio/rlx 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-30", "2027-01-02"]
    y-axis "stars" 18 --> 35
    line [19, 28, 30, 32, 33, 34, 34]
```

2026-12-13 19 → 2027-01-02 34（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6ebcdc2d6c03` · [字段定义](../../DATASET.md)*
