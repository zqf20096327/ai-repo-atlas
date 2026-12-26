# corveil/crow

⭐ 22 · Swift · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/corveil/crow) · 个人维护

**自托管守护进程+Web UI：并行运行多个 AI 编码代理并管理工单流转**

以守护进程（crowd）为核心、浏览器或 Tauri 窗口为纯客户端的会话管理器：为每个工单创建独立 git worktree，在其中启动 Claude Code、Codex、Cursor、OpenCode 等编码代理，驱动 GitHub/GitLab/Jira 看板移动工单状态并跟踪 PR 到合并；可自动回应评审、变基过期分支。要求 Unix-like 主机、Swift 6 工具链、git 与 tmux ≥3.3；目前无稳定版，源码构建为受支持的安装方式。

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

- 每个代理在独立 git worktree 中并行运行，避免互相干扰
- 按工单启动代理、更新看板状态并跟踪 PR 直至合并
- 技能集同时以 Claude Code 插件（corveil-stack）分发
- 只读 MCP 服务器与 Web 密码门控的远程访问机制

## 适用场景

- 同时推进多个工单而不丢失各代理会话与分支对应关系
- 让代理自动处理 PR 评审反馈与过期分支变基
- 从浏览器或桌面窗口统一查看与驱动各代理终端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Crow is a self-hosted daemon and web UI for running AI coding agents — Claude Code, Codex, Cursor, OpenCode and othe
> L5: **Why.** One coding agent in one terminal is easy. Five at once is not: each needs its own branch and checkout so th
> L99: > Install commands above are macOS/Homebrew; on Linux use your distribution's package manager (e.g. `apt install gi

## 星数曲线

```mermaid
xychart-beta
    title "corveil/crow 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-27 21 → 2026-12-26 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d327f9e18314` · [字段定义](../../DATASET.md)*
