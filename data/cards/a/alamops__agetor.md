# alamops/agetor

⭐ 147 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/alamops/agetor) · [官网](https://agetor.dev) · 个人维护

**本地看板编排器：并行运行多个 CLI 编码 agent**

本地优先的看板应用，把 Claude Code、Codex、Cursor 等 8 种编码 agent CLI 作为 harness 并行运行：每张卡片对应一个提示词、仓库与 harness，运行时创建隔离的 git worktree 并在其中启动 agent 自身的 CLI，对话流式显示在面板上。提供 Pipeline 编排、多账号备份切换、用量统计、diff 审查与 GitHub/GitLab/Bitbucket 集成。无账号、无云中继、无遥测，不安装 hooks 或 MCP server。基于 Bun 构建，MIT 许可，提供 macOS 与 Windows 桌面安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种 harness 并行运行，每任务独立 git worktree 与分支
- Agent host 后台进程保证重启安全，退出后可恢复进行中的回合
- Pipeline 画布把多个 Agent 串成 Plan→Implement→Review 图
- 同 harness 多账号 stack，配额耗尽自动按序切换并延续对话

## 适用场景

- 同时开多个编码 agent 在同一仓库的不同任务上并行干活
- 在一张看板上审查、答复和合入多个 agent 的产出
- 用备份账号避免单个 Claude Code/Codex 账户限额中断任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The harness orchestrator.**
> L20: Coding agents are good enough now that the limiting factor is you: one terminal, one conversation, one branch at a 
> L34: - **Eight harnesses, many accounts.** Run Claude Code, Codex, Cursor, Gemini CLI, fx, Antigravity, GitHub Copilot a

## 星数曲线

```mermaid
xychart-beta
    title "alamops/agetor 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 135 --> 147
    line [136, 137, 139, 140, 142, 143, 144, 145, 146, 146]
```

2026-11-18 136 → 2026-12-17 146（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f2f9beb762e8` · [字段定义](../../DATASET.md)*
