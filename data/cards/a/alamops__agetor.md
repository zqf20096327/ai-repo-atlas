# alamops/agetor

⭐ 144 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/alamops/agetor) · [官网](https://agetor.dev) · 个人维护

**本地铁看板：并行运行多个 CLI 编码代理并用 git worktree 隔离**

本地优先的桌面看板应用，把编码代理任务组织为卡片，覆盖 Backlog→Running→Blocked→Review 流转。按下 Run 时为每个任务创建独立 git worktree（独立分支），在其中启动用户已安装的代理 CLI（Claude Code、Codex、Cursor、Gemini CLI、fx、Antigravity、GitHub Copilot、OpenCode 共 8 种），并将结构化会话流式显示在侧栏。支持把多个 Agent 串成 Pipeline 图、双账号 failover（Stacks）、用量面板与 GitHub/GitLab/Bitbucket 集成。不含云中继、遥测与账号系统；六个非默认 harness 标注为 experimental。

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

- 每任务独立 git worktree（分支 agetor/<id>-<slug>）避免并行冲突
- 8 种 harness 接入，保留各 CLI 原有登录、skills、MCP 与配置
- 同款 harness 多账号 Stack，配额耗尽自动切换并延续会话
- Pipeline 画布将 Agent 链为 Plan→Implement→Review 类图结构

## 适用场景

- 同时用多个编码代理在同一仓库并行开发互不干扰
- 用看板统一查看、回复与审查多个代理会话的产出
- 多账号场景下代理配额耗尽时自动切到备用账号继续任务
- 通过 issue 评论发起任务并用 PR 流程交付代理工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: A local-first kanban for running Claude Code, Codex, Cursor, Gemini CLI, fx, Antigravity, GitHub Copilot and OpenCod
> L20: Coding agents are good enough now that the limiting factor is you: one terminal, one conversation, one branch at a 
> L62: A **harness** is the agent CLI Agetor drives. Agetor launches the real binary on your `PATH` with your existing log

## 星数曲线

```mermaid
xychart-beta
    title "alamops/agetor 星数(近 14 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 121 --> 146
    line [123, 125, 128, 131, 133, 134, 136, 137, 139, 140, 142, 143, 144, 144]
```

2026-11-08 123 → 2026-12-08 144（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1f6fceef2e77` · [字段定义](../../DATASET.md)*
