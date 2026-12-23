# corveil/crow

⭐ 22 · Swift · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/corveil/crow) · 个人维护

**并行运行多个 AI 编码 agent 的自托管会话管理器**

Crow 是自托管 daemon 加 Web UI：以 git worktree 隔离各 agent 会话，从 GitHub/GitLab/Jira 工单板领取任务后自动创建 worktree、以工单为上下文启动编码 agent、移动工单状态并跟踪 PR 直至合并，还可自动审查 PR、回应评审意见与 rebase。管理端提供技能插件（诊断、分诊、PR 评审等），另有 Tauri 桌面外壳、只读 MCP 服务器与 Agent SDK 运行时。需 Unix 主机、Swift 6 工具链、tmux 与已安装的 agent CLI，暂无稳定版，源码构建为受支持的安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 会话运行在独立 git worktree，绑定工单与 PR
- 支持 Claude Code、Codex、Cursor、OpenCode、Grok Build 等多个编码 agent，按会话选择
- 驱动 gh/glab/acli CLI，从 GitHub/GitLab/Jira 工单板取任务并更新状态
- 技能以 Claude Code 插件（corveil-stack）形式分发，另有只读 MCP 服务器

## 适用场景

- 同时推进多个工单而不丢失各 agent 会话的上下文
- 让 agent 自动跟进 PR 评审意见、失败检查与分支 rebase
- 在自托管环境通过浏览器或桌面窗口统一管理编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Crow is a self-hosted daemon and web UI for running AI coding agents — Claude Code, Codex, Cursor, OpenCode and othe
> L72: `crowd` is the only process you run, and it drives `git`, `tmux`, and the coding agents on the host — so it needs a
> L97: > Install commands above are macOS/Homebrew; on Linux use your distribution's package manager (e.g. `apt install gi

## 星数曲线

```mermaid
xychart-beta
    title "corveil/crow 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-24 21 → 2026-12-23 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `53ed77add1fc` · [字段定义](../../DATASET.md)*
