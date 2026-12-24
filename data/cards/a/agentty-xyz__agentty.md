# agentty-xyz/agentty

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/agentty-xyz/agentty) · [官网](https://agentty.xyz) · 组织维护

**终端里的 AI 编码 agent 运行环境（ADE）**

用 Rust 编写的开源工具集：核心产品 Agentty ADE 在终端中以会话方式运行 AI 编码 agent，每个会话运行在独立的 Git worktree 分支上，合并前可查看输出与 diff。配套组件包括：Harness（终端模型对话与 serve 协议）、Sync（MCP 任务记录自托管服务器）、Remote（端到端加密的远程操控）、Vision（GitHub Actions 中的 PR 只读模型评审）、Usage（Claude Code 用量统计）等，另提供 ag-router/ag-harness 等 Rust 库供嵌入自有应用。需 Git 与已登录的 agent CLI。0.y 阶段可能引入破坏性变更。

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

- 每个 agent 会话运行在独立 Git worktree 分支，合并前可审查 diff
- ag-router 提供跨模型提供商的统一 Rust API（对话/工具调用/嵌入）
- Sync 通过 MCP 记录 agent 任务与里程碑，可本地或 Fly.io 自托管
- Vision 在 GitHub Actions 中以任意模型做只读 PR 评审

## 适用场景

- 在终端并行运行多个 AI 编码 agent 并逐个审查合并
- 自托管记录 agent 在项目中完成任务的工作日志
- 在 CI 中对 pull request 做模型自动评审
- 在自己的 Rust 应用中嵌入 agent/harness 能力

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: Agentty is a set of open-source tools for agentic development, built with Rust: a
> L26:  terminal ADE (Agentic Development Environment). It runs AI coding agents in sessions,
> L60: - **`ag-router`**: one Rust API for structured chat, tool

## 星数曲线

```mermaid
xychart-beta
    title "agentty-xyz/agentty 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-20", "2026-12-24"]
    y-axis "stars" 41 --> 49
    line [42, 44, 45, 46, 47, 48, 48]
```

2026-11-25 42 → 2026-12-24 48（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6ed8bee991a0` · [字段定义](../../DATASET.md)*
