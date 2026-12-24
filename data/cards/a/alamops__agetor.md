# alamops/agetor

⭐ 149 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/alamops/agetor) · [官网](https://agetor.dev) · 个人维护

**本地看板编排器：并行运行多个 CLI 编码 agent**

桌面应用（macOS/Windows/Linux），把看板作为控制面驱动用户已安装的编码 agent CLI：每个任务卡片对应一个提示词、仓库和 harness，运行时创建独立 git worktree 并在其中启动该 CLI。支持 9 种 harness、任务状态自动流转、跨 harness 备用账号栈、多 agent 流水线画布、结构化实时会话转录、提问/审批卡片、diff 审查与 GitHub/GitLab/Bitbucket 集成。本地优先，无账号、无云中继、无遥测；MIT 许可，基于 Bun 构建，提供安装包与自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种 harness 并行运行，每个任务独立 git worktree 隔离
- 备用账号栈：额度耗尽时在同一会话上转移到下一个账号
- Agent 可复用配置与 Pipelines 流水线画布（Plan → Implement → Review 等）
- 重启安全：agent host 后台进程记录日志，重启后重放并恢复待处理请求

## 适用场景

- 同时开多个编码 agent 在同一仓库的不同分支上并行干活
- 用看板统一审查、答复和合入多个 agent 的产出
- 多账号额度轮换，避免任务因限额中断

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: A local-first kanban for running Claude Code, Codex, Cursor, Gemini CLI, fx, Antigravity, GitHub Copilot, OpenCode a
> L20: Coding agents are good enough now that the limiting factor is you: one terminal, one conversation, one branch at a 
> L64: A **harness** is the agent CLI Agetor drives. Agetor launches the real binary on your `PATH` with your existing log

## 星数曲线

```mermaid
xychart-beta
    title "alamops/agetor 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-24"]
    y-axis "stars" 136 --> 149
    line [137, 139, 140, 142, 143, 144, 145, 146, 147, 148]
```

2026-11-25 137 → 2026-12-24 148（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `705e8d3d6b1b` · [字段定义](../../DATASET.md)*
