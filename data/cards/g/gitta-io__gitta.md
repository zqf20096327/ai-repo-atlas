# gitta-io/gitta

⭐ 3 · Rust · Apache-2.0 · 推送 2026-11-02 · [GitHub](https://github.com/gitta-io/gitta) · [官网](https://gitta.io) · 组织维护

**让多个并行 AI 编码代理互不破坏代码的 git 协作工具**

在单仓库上同时运行多个编码代理时，gitta 监控各代理的 Git worktree，当某代理修改了另一代理新代码所依赖的函数时，通过 hooks 或 MCP 在对方会话内发出警告。git merge/pull/push 前对合并后代码运行用户配置的测试命令（gate），失败则阻止合入。支持 Claude Code、Cursor、Codex 等工具，提供 GitHub Action 做 PR 相互检查，Linux 上另有 gitta-fs/gitta-sandbox 隔离代理工作区。提供商业版 gitta Enterprise。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理会话内警告：Claude Code 经 hooks、Cursor/Codex 经 MCP 传递变更与失败测试信息
- git merge 前在合并代码上运行 gate 测试，失败阻止合入
- 自动发现任意工具创建的 Git worktree
- 支持 Python/TS/Go/Rust/Java 等 10 种语言的代码读取

## 适用场景

- 多个 AI 代理并行开发同一仓库时互相感知依赖变更
- 合入代理分支前自动验证组合代码通过测试
- 用 GitHub Action 检查开放 PR 之间的冲突

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9:  Run several coding agents on one repository at once. gitta tells each agent when another one
> L116: - **Warnings inside the agent's session.** Claude Code hears from gitta through hooks, and Cursor and Codex throug
> L129: gitta works with Claude Code, Cursor, Codex and any tool that makes Git worktrees, and with pull requests on GitHu

## 星数曲线

```mermaid
xychart-beta
    title "gitta-io/gitta 星数(近 2 点)"
    x-axis ["2026-10-24", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-10-24 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3ab600eec329` · [字段定义](../../DATASET.md)*
