# agentty-xyz/agentty

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/agentty-xyz/agentty) · [官网](https://agentty.xyz) · 组织维护

**开发者在终端运行和管理 AI 编码 agent 的环境**

Rust 编写的开源工具集：核心是终端 ADE（Agentic Development Environment），以会话形式运行 AI 编码 agent，每个会话独立使用 Git worktree 分支，合并前可审查输出与 diff。附带的 harness、router、远程控制与工作记录组件以应用与 Rust 库两种形式提供，可组合嵌入自有应用。需要 Git 与已登录的 agent CLI 或模型；项目处于 0.y.z 阶段，可能出现破坏性变更。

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

- 终端 ADE 按 Git worktree 分支隔离各 agent 会话
- ag-router 提供跨模型提供商的统一 Rust API（chat/工具调用/embeddings）
- Agentty Vision 经 GitHub Actions 对 PR 做只读模型审查
- Sync 以 MCP 记录 agent 承接的任务与里程碑

## 适用场景

- 并行运行多个 AI 编码 agent 并在合并前审查 diff
- 通过浏览器或手机远程跟进和操控 agent 会话
- 自托管同步服务器记录项目内 agent 工作进展

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Agentty is a set of open-source tools for agentic development, built with Rust: a
> L26:  terminal ADE (Agentic Development Environment). It runs AI coding agents in sessions,
> L58: - **`ag-router`**: one Rust API for structured chat, tool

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `49776bbabdcc` · [字段定义](../../DATASET.md)*
