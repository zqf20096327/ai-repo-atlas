# 2witstudios/PurePoint

⭐ 28 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/2witstudios/PurePoint) · [官网](https://PurePoint.dev) · 个人维护

**给开发者管理多个编码 agent 的多路复用工作区与编排 CLI**

面向使用编码 agent 的开发者：把 agent 对话、终端、文件编辑器、diff 和浏览器放在同一工作区的多路复用应用，并提供 `pu` CLI 用于编排嵌套 git worktree 的 agent 任务流。每个任务对应一个 worktree，子任务派生子 worktree，子 PR 指向父分支实现堆叠式审查。支持 Mac/Windows/Linux 组成 mesh，agent 在持有代码的机器上运行，可从手机查看、批准和应答。不含托管模型，需用户自行安装并登录已有 agent（Claude Code、Codex、OpenCode、Pi 或任意 ACP agent/CLI）。桌面版支持 macOS 与 Windows，Linux 提供守护进程安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任意标签页可承载 agent、终端、文件、diff 或浏览器页面
- 嵌套 git worktree：任务-子任务各有分支与 checkout，子 PR 指向父分支
- `pu` CLI 全命令支持 --json，发送带回执可等待
- BYO Agent Kit：开源 Rust crate 提供统一对话层

## 适用场景

- 把大改动拆成多个 worktree 让 agent 并行工作并逐个审查
- 在手机上批准、应答服务器上持续运行的 agent
- 用 `pu spawn`/`pu swarm` 让 agent 互相委派子任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The multiplexer for coding agents.**
> L5: Agents, terminals, files and a browser in one workspace. Orchestrate them from the `pu` CLI, steer them from your ph
> L70: PurePoint has no hosted model and no account to create. Each agent runs its own program under the plan you're alrea

## 星数曲线

```mermaid
xychart-beta
    title "2witstudios/PurePoint 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-25", "2026-12-31"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-01 27 → 2026-12-31 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bef5ab2a5a06` · [字段定义](../../DATASET.md)*
