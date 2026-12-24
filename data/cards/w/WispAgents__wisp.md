# WispAgents/wisp

⭐ 22 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/WispAgents/wisp) · [官网](https://trywisp.dev/) · 个人维护

**把编码 Agent 当代码声明并并行运行的任务编排工具**

Wisp Agents 是一个编码 Agent 编排与管理工具：将 Claude Code、Codex、Cursor CLI、opencode 等已有 Agent 以 .wisp/ 文件形式声明在仓库中，通过 wisp plan/apply 部署；每个任务在独立 git worktree 中运行，支持本机、其他计算机或云端并行执行；提供 wisp blame 追踪每行代码由哪个任务写出、wisp workflows why 调试运行记录。以 Rust 单二进制为核心，提供桌面应用、手机应用、TUI 和 CLI 四种入口，需用户自备已登录的编码 Agent。当前处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将 Agent 团队、MCP 服务器、工作流以 .wisp/ 文件声明在仓库并通过 PR 审查
- 每任务独立 git worktree，多 Agent 并行运行，wisp blame 溯源每行代码归属
- 桌面/手机/TUI/CLI 四种入口，另提供 Chrome 扩展从网页发起任务
- wisp Cloud 与团队 hub：SSO/SAML/SCIM 登录与审计日志

## 适用场景

- 在同一仓库并行运行多个编码 Agent 处理不同任务
- 声明式管理团队共享的 Agent、触发器与工作流
- 溯源某行代码由哪个 Agent 任务写出以及当时的指令

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L20: Wisp Agents (trywisp.dev) runs the coding agents you already use, **Claude Code, Codex, Cursor CLI, opencode, GitHu
> L24: - **Declare.** Your agents, crew, machines, skills, MCP servers, rules and workflows as files in your repo's `.wisp
> L41: You need at least one coding agent installed and signed in (`claude`, `codex`, `cursor-agent`, `opencode`, `copilot

## 星数曲线

```mermaid
xychart-beta
    title "WispAgents/wisp 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13 --> 23
    line [14, 15, 16, 17, 18, 19, 20, 21, 22, 22]
```

2026-11-25 14 → 2026-12-24 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `28277db305cd` · [字段定义](../../DATASET.md)*
