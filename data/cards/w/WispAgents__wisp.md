# WispAgents/wisp

⭐ 21 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/WispAgents/wisp) · [官网](https://trywisp.dev/) · 个人维护

**把多个编码 agent 声明为代码，并行运行并逐行追踪其改动**

一个编码 agent 的编排与追踪工具：将 Claude Code、Codex、Cursor CLI 等已有 agent 以文件形式声明在仓库的 .wisp/ 目录中，每个任务在独立 git worktree 中并行运行，并记录每行代码由哪个任务写入（wisp blame）、可恢复与重放任务运行（replay/rerun）。提供桌面应用、手机应用、TUI 和 CLI 四种入口，支持工作流、触发器、团队 hub（SSO/SAML/SCIM）与自建 Grid 服务器。使用需至少一个已安装并登录的编码 agent。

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

- agent、工作流、MCP 服务器等以 .wisp/ 文件声明，wisp plan/apply 管理变更
- 每个任务在独立 git worktree 运行，wisp blame 追踪每行代码的来源任务
- 桌面/手机/TUI/CLI 四种入口，并可通过 MCP 供自己的 agent 调用
- 单一 Rust 二进制运行 server/CLI/TUI，带性能预算与 CI 门禁

## 适用场景

- 在仓库中并行运行多个编码 agent 处理不同任务
- 审查 agent 写入的每一行代码并按任务归因
- 通过 pull request 管理团队共享的 agent 配置与工作流

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L20: Wisp Agents (trywisp.dev) runs the coding agents you already use, **Claude Code, Codex, Cursor CLI, opencode, GitHu
> L24: - **Declare.** Your agents, crew, machines, skills, MCP servers, rules and workflows as files in your repo's `.wisp
> L36: Everything works four ways, the **desktop app**, the **phone app**, the **TUI** and the **CLI**, and from your own

## 星数曲线

```mermaid
xychart-beta
    title "WispAgents/wisp 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-18", "2026-12-20"]
    y-axis "stars" 11 --> 22
    line [12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 21]
```

2026-11-21 12 → 2026-12-20 21（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ad696b478784` · [字段定义](../../DATASET.md)*
