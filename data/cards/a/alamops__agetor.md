# alamops/agetor

⭐ 158 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/alamops/agetor) · [官网](https://agetor.dev) · 个人维护

**本地优先看板，并行运行多个 CLI 编码 agent，每个任务独立 git worktree**

桌面应用，把看板作为驱动已有编码 agent CLI 的控制面：每张卡片对应一个提示词、仓库与 harness，按下 Run 后创建隔离的 git worktree 并在其中启动 agent 自身的 CLI，对话流式展示在面板上，卡片随任务状态自动移动。支持 9 种 harness（Claude Code、Codex、Cursor、Gemini CLI、fx、Antigravity、GitHub Copilot、OpenCode、Rovo CLI），提供可复用的 Agent 配置、画布式 Pipeline 编排、模型运行时发现、问答卡片、diff 审查与 GitHub/GitLab/Bitbucket 集成。本地运行，无账号、无云中继、无遥测；每个 agent 在独立后台进程中运行，重启后可恢复进行中的回合；通过驱动用户已安装的真实 CLI 工作，不代理也不重实现 agent。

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

- 每任务独立 git worktree，固定基线 commit，支持同仓库并行
- 9 种 harness 并行运行，通过 Agent SDK/ACP/stdin JSON 等各自协议驱动真实 CLI
- 画布式 Pipeline：多个 Agent 组成可复用图（分支/扇出/循环）
- 重启安全：agent host 后台进程记录日志，重连去重回放

## 适用场景

- 在同一个仓库上并行运行多个编码 agent 而互不冲突
- 把 Plan→Implement→Review 流程编排成可复用的 Pipeline 卡片
- 无需终端即可管理 Claude 的 MCP 服务器、插件与 skills
- 在应用内审查 diff 并把选中行作为追问发回 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The harness orchestrator.**
> L6: A local-first kanban for running Claude Code, Codex, Cursor, Gemini CLI, fx, Antigravity, GitHub Copilot, OpenCode a
> L20: Coding agents are good enough now that the limiting factor is you: one terminal, one conversation, one branch at a 

## 星数曲线

```mermaid
xychart-beta
    title "alamops/agetor 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 141 --> 159
    line [142, 143, 144, 145, 146, 147, 148, 149, 150, 156, 158, 158]
```

2026-12-03 142 → 2027-01-02 158（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `d319dbc5690c` · [字段定义](../../DATASET.md)*
