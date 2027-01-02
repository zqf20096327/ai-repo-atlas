# smyrgeorge/agent-workspace

⭐ 16 · Emacs Lisp · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/smyrgeorge/agent-workspace) · 个人维护

** Emacs 中多编码 agent 协同工作的编排应用**

Emacs 包：将多个编码 agent 组成 crew 在同一项目上协作，每个 agent 有名称、角色、颜色与状态，在独立 git worktree 与分支中工作。提供 issue 面板、agent 舞台、Activity 聊天面板的统一界面；角色以 Markdown 文件定义（权限、模型、指令）；支持自动领取 issue 的循环、流程（flow）定义、监控器与合并分支视图。依赖 Emacs 29.1+、agent-shell、git 与 Beads 的 bd，目前 issue 跟踪仅支持 Beads。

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

- 每个 agent 独立 git worktree 与分支，互不干扰
- 角色与 crew 以 Markdown 文件定义，内置 12 个角色与 3 个 crew
- agent 自动领取 issue 并通过 issue 交接工作
- 提供 pulse 统计、minimap 与监控器（停滞提醒等）

## 适用场景

- 在 Emacs 中让多个 agent 分工处理项目 issue
- 让 builder/tester/reviewer 角色组成自动流转的开发流程
- 从手机经 Telegram 扩展查看和指挥 agent crew

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A crew of coding agents on one project, run from one app in Emacs.**
> L30: - **Any agent agent-shell runs**: Claude Code by default; Codex, Gemini CLI, OpenCode, Qwen Code, Copilot, Goose an
> L143: - agent-shell, installed as a dependency.

## 星数曲线

```mermaid
xychart-beta
    title "smyrgeorge/agent-workspace 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 17
    line [3, 4, 5, 7, 8, 11, 13, 15, 16, 16]
```

2026-12-07 3 → 2027-01-02 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b6cbbb57934f` · [字段定义](../../DATASET.md)*
