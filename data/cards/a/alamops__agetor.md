# alamops/agetor

⭐ 147 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/alamops/agetor) · [官网](https://agetor.dev) · 组织维护

**本地优先看板，并行运行多个 CLI 编码 agent**

Agetor 是一个本地优先的桌面看板应用，用于并行运行 Claude Code、Codex、Cursor、Gemini CLI 等 9 种 CLI 编码 agent：每张卡片对应一条提示词、一个仓库和一个 harness，运行时为任务创建独立 git worktree，驱动 agent 自身的 CLI 并把对话流式展示在看板上。任务按 Backlog→Running→Blocked→Review 流转，支持 Agent 配置档案复用、Pipelines 图形化串联、账号额度堆叠切换、diff 审查与 GitHub/GitLab/Bitbucket 集成。应用本地运行，无账号、无遥测，提供 macOS/Windows/Linux 版本，MIT 许可。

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

- 9 种 harness 并行运行，每任务独立 git worktree 与分支
- Agent host 后台进程保证重启安全，日志回放不重复
- Pipelines 将 Agent 串联为可复用图（分支/扇出/循环）
- 同 harness 多账号堆叠，额度耗尽自动切换并延续对话

## 适用场景

- 同时让多个编码 agent 在同一仓库的不同分支上并行工作
- 在一个看板里审查、回复和推进多个 agent 会话
- 用 Pipeline 把计划、实现、审查串成自动化流程
- 多个账号额度轮换，避免任务因限流中断

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The harness orchestrator.**
> L20: Coding agents are good enough now that the limiting factor is you: one terminal, one conversation, one branch at a 
> L64: A **harness** is the agent CLI Agetor drives. Agetor launches the real binary on your `PATH` with your existing log

## 星数曲线

```mermaid
xychart-beta
    title "alamops/agetor 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23"]
    y-axis "stars" 136 --> 148
    line [137, 139, 140, 142, 143, 144, 145, 146, 147, 147]
```

2026-11-24 137 → 2026-12-23 147（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `7fd15b10dd90` · [字段定义](../../DATASET.md)*
