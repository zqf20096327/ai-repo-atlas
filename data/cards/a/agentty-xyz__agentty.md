# agentty-xyz/agentty

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/agentty-xyz/agentty) · [官网](https://agentty.xyz) · 组织维护

**Rust 编写的 agentic 开发工具集：harness、路由、任务跟踪与 PR 审查**

面向 agentic 开发的 Rust 开源工具集，包含多个应用与库：终端内与模型对话的 Harness、经 MCP 记录 agent 任务的自托管 Sync 服务器、通过 GitHub Actions 运行的只读 PR 审查工具 Vision、终端应用端到端测试框架 Testty，以及统计 Claude Code 用量的 Usage 和打包 Cargo workspace 发布的 Release。另提供 ag-harness、ag-router 等库供嵌入自有应用。部分工具尚未发布需从源码安装，主终端应用 Agentty ADE 已弃用于 v0.26.0，0.y.z 版本可能引入破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ag-router 提供跨模型提供商的结构化对话、工具调用与嵌入的统一 Rust API
- Sync 经 MCP 记录 agent 任务，可本地或 Fly.io 运行
- Vision 经 GitHub Actions 对 PR 做只读模型审查
- Testty 经真实 PTY 做终端应用端到端测试

## 适用场景

- 为仓库搭建终端内的模型对话与 agent 会话
- 自托管跟踪 agent 在项目中认领与完成的任务
- 在 CI 中对 PR 运行模型审查
- 对终端应用做真实 PTY 的端到端测试

## 场景标签

`代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: Agentty is a set of open-source tools for agentic development, built with Rust: an agent
> L46: - **`ag-harness`**: a Rust library for LLM agents with
> L48: - **`ag-router`**: one Rust API for structured chat, tool

## 星数曲线

```mermaid
xychart-beta
    title "agentty-xyz/agentty 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-20", "2027-01-01"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-12-03 46 → 2027-01-01 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7923bef680d7` · [字段定义](../../DATASET.md)*
