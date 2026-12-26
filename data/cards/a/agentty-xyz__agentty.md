# agentty-xyz/agentty

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/agentty-xyz/agentty) · [官网](https://agentty.xyz) · 组织维护

**终端中的 ADE：在会话中运行 AI 编码 agent 并审查其改动**

一套 Rust 编写的开源 agentic development 工具集，包含终端 ADE（在独立 Git worktree 分支上按会话运行 AI 编码 agent，合并前展示各会话输出与 diff）、带 serve 协议的模型聊天 harness、基于 MCP 记录任务完成情况的自托管 Sync 服务器、经 GitHub Actions 执行的只读 PR 审查工具 Vision、PTY 端到端测试框架 Testty，以及若干可嵌入应用的 Rust 库（ag-harness/ag-router/ag-sync/ag-vision）。ADE 需要本机 Git 和已登录的 agent CLI。项目处于 0.y.z 阶段，可能引入破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 终端 ADE：每个 AI agent 会话运行在独立 Git worktree 分支，合并前审查输出与 diff
- 内置 harness：对仓库的终端聊天，带 deny-by-default 工具与持久会话（库形式）
- ag-router 提供跨模型提供商的结构化聊天、工具调用与 embeddings 的单一 Rust API
- Sync 通过 MCP 记录 agent 承接、备注与完成的任务，支持本地或 Fly.io 部署

## 适用场景

- 在终端并行运行多个 AI 编码 agent 会话并逐个审查合并
- 用 Sync 服务器以任务/里程碑形式记录项目中 agent 的工作
- 在 CI 中让模型对 pull request 做只读审查
- 在自己应用中嵌入 agent harness、router 或任务记录库

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Agentty is a set of open-source tools for agentic development, built with Rust: a
> L25:  terminal ADE (Agentic Development Environment). It runs AI coding agents in sessions,
> L28:  CLI (Codex, Claude, or Antigravity) or a model for its built-in harness agent.

## 星数曲线

```mermaid
xychart-beta
    title "agentty-xyz/agentty 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-20", "2026-12-26"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 47, 48, 48]
```

2026-11-27 44 → 2026-12-26 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `06dc318e47b9` · [字段定义](../../DATASET.md)*
