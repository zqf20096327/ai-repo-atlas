# smyrgeorge/agent-workspace

⭐ 13 · Emacs Lisp · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/smyrgeorge/agent-workspace) · 个人维护

**让多个编码 agent 以团队形式协作一个项目的 Emacs 应用**

一个 Emacs 包，把多个编码 agent 组织为同一项目上的 crew：每个 agent 有名字、角色、颜色与状态，在各自的 git worktree 与分支上工作，互不干扰用户的检出。角色以 Markdown 文件定义（含权限、模型、接单范围），issue 来自 Beads（bd），agent 自主领取任务并通过 issue 交接。界面包含 issue 列表、每 agent 一个窗格的舞台与 crew 聊天室，支持合并审查、举手审批、事件收件箱与 JSON 命令行。要求 Emacs 29.1+、agent-shell、git 与 bd；目前 issue 跟踪仅支持 Beads，包尚未上架 MELPA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每 agent 独立 git worktree 与分支，按 issue 命名
- 角色与 crew 均为 Markdown 文件，内置 12 个角色与 3 个 crew
- 支持 agent-shell 可运行的多种编码 agent（默认 Claude Code）
- bin/agent-workspace 命令行以 JSON 驱动全部操作

## 适用场景

- 让多个编码 agent 并行处理项目 issue 并逐分支审查合并
- 按角色组建 builder/tester/reviewer 协作流水线
- 从脚本或 CI 向 agent 投递事件

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A crew of coding agents on one project, run from one app in Emacs.**
> L28: - **Any agent agent-shell runs**: Claude Code by default; Codex, Gemini CLI, OpenCode, Qwen Code, Copilot, Goose an
> L168: Emacs runs each agent as an agent-shell session in its own worktree, `.agent-shell/worktrees/ROLE-NAME`, and follo

## 星数曲线

```mermaid
xychart-beta
    title "smyrgeorge/agent-workspace 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 14
    line [3, 4, 5, 7, 8, 11, 13, 13]
```

2026-12-07 3 → 2026-12-29 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `322eaa91fe95` · [字段定义](../../DATASET.md)*
