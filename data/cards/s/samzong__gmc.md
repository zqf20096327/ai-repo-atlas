# samzong/gmc

⭐ 27 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/samzong/gmc) · [官网](https://gmc.samzong.me) · 个人维护

**为并行 AI agent 管理多 worktree 并用 LLM 生成提交信息的 Git CLI**

基于 git worktree 的命令行工具，面向同时运行多个 AI 编码 agent 的开发者：克隆为 .bare 布局、批量派生 N 个兄弟 worktree、跨 worktree 共享 .env 与 node_modules、从 GitHub PR 创建审查 worktree；提交环节由 LLM 从暂存 diff 生成 Conventional Commits 消息。API key 存入 OS 凭据存储，`gmc task` 提供 worktree+agent 会话的任务台账，内置可自定义的 plan→code→review→ship 工作流，v1.0.0 公开 CLI 兼容性与 JSON 输出契约。安装走 Homebrew 或 go install。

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

- gmc wt dup 一条命令派生 N 个并行 worktree，共享 .env/node_modules
- LLM 从暂存 diff 生成 Conventional Commits 消息，支持自定义提示模板
- gmc task 内嵌可自定义的 plan→code→review→ship agent 工作流（tmux 中启动）
- JSON 输出供 agent/CI 使用，API key 存入 macOS Keychain 等系统凭据存储

## 适用场景

- 同时让多个 AI agent 在独立 worktree 中并行改代码
- 把暂存改动交给 LLM 自动生成规范提交信息
- 为 GitHub PR 拉起隔离 worktree 做审查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Parallel worktrees for parallel AI agents — plus AI-generated commits. A Git workflow CLI built for the AI coding e
> L110: `gmc task` manages local AI coding tasks on a repo-family ledger: worktree, agent session, runs, events, and logs.
> L40: |**Commit — AI message generation**||

## 星数曲线

```mermaid
xychart-beta
    title "samzong/gmc 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-27 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d87f156ebb77` · [字段定义](../../DATASET.md)*
