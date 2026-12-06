# agentty-xyz/agentty

⭐ 47 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/agentty-xyz/agentty) · [官网](https://agentty.xyz) · 组织维护

**终端中的多 Agent 编码会话管理器，隔离分支并审查 diff**

Agentty 是一个基于 Rust 与 Ratatui 构建的终端 ADE（Agentic Development Environment）：在独立 Git worktree 分支上运行 AI 编码 agent 会话，展示每个会话的输出与 diff，供合并前审查。它通过各提供商官方的非交互式 CLI（codex app-server、claude -p 等）接入 agent，自身不实现 OAuth 或调用私有 API；另提供执行图提案、headless 运行、远程控制（预览）与可关闭的遥测。当前处于 0.y.z 系列，可能引入破坏性变更，采用 Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 会话运行在独立 Git worktree 分支，可审查 diff 后再合并
- 接入 Codex / Claude Code / Antigravity 三种 agent CLI，经官方非交互接口调用
- 支持执行图提案审批、headless 运行、手机/浏览器远程控制会话
- 提供 npm/brew/cargo 等多种安装方式并自动更新

## 适用场景

- 在终端并行运行多个 AI 编码 agent，逐个审查改动后合并
- 通过执行图把复杂任务拆成可审批的节点并推送分支开草稿 PR
- 无终端 UI 的 headless 方式运行单次 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Agentty is an ADE (Agentic Development Environment) for the terminal. It runs AI coding
> L79: Agentty uses each provider's official non-interactive CLI or app-server surface
> L151: - Agents & Models: backends, permissions,

## 星数曲线

```mermaid
xychart-beta
    title "agentty-xyz/agentty 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06"]
    y-axis "stars" 39 --> 48
    line [40, 41, 42, 44, 45, 46, 47, 47]
```

2026-11-06 40 → 2026-12-06 47（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `26ba7c6c32b7` · [字段定义](../../DATASET.md)*
