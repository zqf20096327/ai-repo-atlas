# rawmahn/brain-core

⭐ 15 · Kotlin · MIT · 推送 2026-12-08 · [GitHub](https://github.com/rawmahn/brain-core) · [官网](https://github.com/rawmahn/brain-core#start-a-workspace) · 个人维护

**把记忆、仓库与任务队列集中在一个自有 Git 仓库的 AI agent 指挥中心**

以一个私有 Git 仓库为载体的开源个人 AI Brain：内置 agent 手册（MANUAL.md）、基于 GitHub Issues 的共享任务队列（脚本以标签做状态、claim 分支防竞争）、仓库注册表、若干技能（如无人值守执行任务的 autopilot）与配套 Android 应用 Boss，用于在手机上回答决策卡片和管理任务。通过 git subtree 挂载到用户 Brain 仓库的 core/ 目录，更新用 scripts/core.sh pull；手动安装需 git、python3 与已登录的 gh。MIT 许可，无服务器、无账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 GitHub Issues 的共享任务队列，含 claim 分支防竞争与决策卡片机制
- 记忆、规则与队列以纯 Markdown/Git 文件存储，更换 agent 不迁移数据
- 配套 Android 应用 Boss，用个人 token 直连 GitHub 回答决策卡
- git subtree 挂载共享 core/，用户自有 CLAUDE.md 可覆盖规则

## 适用场景

- 让多个 agent 从同一任务队列自主领取并完成任务
- 在手机上一键回答 agent 提出的决策卡片
- 把项目笔记、决策与状态持久化在自己的 Git 仓库中
- 切换 Claude Code/Codex/Antigravity 时保留全部上下文

## 场景标签

`编码 Agent` `知识库管理` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: **The open-source core for your personal AI Brain.** One private Git repo (your **Brain**, or command center) that r
> L46: - **A task queue on GitHub issues** (`scripts/task.sh`): statuses as labels, race-safe claims as commits on `claim/
> L81: You don't need a custom orchestrator, database, or always-on server to run autonomous agents. Everything an agent n

## 星数曲线

```mermaid
xychart-beta
    title "rawmahn/brain-core 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-10 15 → 2026-12-12 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `8acfd33e8ac4` · [字段定义](../../DATASET.md)*
