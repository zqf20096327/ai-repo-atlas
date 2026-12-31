# gethrbr/harbor

⭐ 94 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/gethrbr/harbor) · [官网](https://gethrbr.com) · 个人维护

**为编程 agent 提供共享记忆与命令护栏的本地管理应用**

Harbor Code 在本机一个应用中运行用户的编程 agent（Claude Code、Codex、Cursor、GitHub Copilot、Gemini CLI、OpenCode），并让它们共享同一份记忆：在某个 agent 中纠正的规则会传递给其他 agent。机制上通过为每个 agent 注入 hooks 与 MCP server，在每次提示前按任务下发适配规则，会话结束时用户决定保留或丢弃所学内容；每次命令执行前护栏拦截 `git push --force`、`rm -r`、`git reset --hard` 等危险命令。要求 Node 22.12+ 且至少装有一个已登录的编程 agent，数据仅在本机，无账号与 AI key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 agent 共享记忆：一个 agent 学到的规则供全部 agent 使用
- 每次命令前的护栏：拦截危险命令并说明原因，可自设规则
- 聊天中途切换 agent，上下文与规则随聊天迁移
- 内置 Git 工作流：每聊天一个 worktree、diff 查看、提交与 PR

## 适用场景

- 在多个编程 agent 之间统一维护团队规则，改一次全生效
- 防止 agent 执行强推、递归删除等危险 Git/文件命令
- 在 agent 额度用尽时无缝把当前聊天交给另一个 agent
- 集中查看并修复各 agent 规则文件的重复与冲突

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17: Harbor Code runs the coding agents on your machine in one app, and gives them one memory. Correct
> L24: It works with Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and OpenCode. If an agent is
> L81: 1. **`harbor local` connects your agents.** Each one gets Harbor's hooks and an MCP server in its

## 星数曲线

```mermaid
xychart-beta
    title "gethrbr/harbor 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 102
    line [5, 9, 12, 32, 75, 80, 83, 84, 88, 92, 93, 92, 94, 94]
```

2026-12-04 5 → 2026-12-31 94（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `080c59adf5fe` · [字段定义](../../DATASET.md)*
