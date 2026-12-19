# alamops/agetor

⭐ 147 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/alamops/agetor) · [官网](https://agetor.dev) · 个人维护

**为并行运行多个 CLI 编码 agent 提供本地看板编排**

本地优先的桌面看板应用，将 Claude Code、Codex、Cursor、Gemini CLI、fx、Antigravity、GitHub Copilot、OpenCode 等 agent CLI 汇集到一个控制面：每张卡片对应一条提示、一个仓库和一个 harness，运行时在独立 git worktree 中启动真实 CLI 并将对话流式展示到看板。支持多账号备份堆栈、Agent 配置档案、画布式 Pipeline 编排、问答/审批卡片、diff 审查与 GitHub/GitLab/Bitbucket 集成。无账号、无云端中继、无遥测，不安装 hook 或 MCP 服务器，不替代用户已有的 agent 登录与设置。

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

- 每个任务在独立 git worktree 与后台 agent host 进程中运行，重启安全
- 八种 harness 并行驱动，支持同 harness 多账号堆栈自动切换
- 画布式 Pipeline 将 Agent 链成 Plan→Implement→Review 等图结构
- 运行时从 harness CLI 发现模型与 effort 列表

## 适用场景

- 在同一仓库上并行运行多个编码 agent 而互不冲突
- 用看板集中审查、回复和合入多个 agent 的工作
- 将多个账号组成堆栈，配额耗尽时自动接力继续任务
- 把终端里已开始的 Claude Code/OpenCode 会话导入看板继续

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: A local-first kanban for running Claude Code, Codex, Cursor, Gemini CLI, fx, Antigravity, GitHub Copilot and OpenCod
> L22: **Agetor doesn't replace your agents, and it doesn't replace your harness.** Claude Code is still Claude Code, with
> L63: A **harness** is the agent CLI Agetor drives. Agetor launches the real binary on your `PATH` with your existing log

## 星数曲线

```mermaid
xychart-beta
    title "alamops/agetor 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 135 --> 148
    line [136, 137, 139, 140, 142, 143, 144, 145, 146, 147, 147]
```

2026-11-20 136 → 2026-12-19 147（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1f6400057da8` · [字段定义](../../DATASET.md)*
