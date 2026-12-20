# outer-loop/brain-core

⭐ 15 · Kotlin · MIT · 推送 2026-12-16 · [GitHub](https://github.com/outer-loop/brain-core) · [官网](https://github.com/outer-loop/brain-core#start-a-workspace) · 组织维护

**AI agent 的个人指挥中枢：一个自有 Git 仓库存记忆、规则与任务队列**

Brain Core 是挂载在用户私有 Git 仓库（称为 Brain）内的开源引擎，把 agent 手册（MANUAL.md）、仓库注册表（repos.yaml）、基于 GitHub Issues 的任务队列与技能脚本集中在一处。多个编码 agent（Claude Code、Codex、Antigravity 等）从同一队列自主领取任务，需要用户决策时生成可在手机上作答的 decision card；配套 Android 应用 Boss 通过用户自己的 GitHub token 访问队列。运行仅需 git、python3 和已登录的 gh，MIT 许可，无服务器与订阅。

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

- 纯 Git 实现：普通文件、commit 与 GitHub Issues，无数据库、无服务器
- 基于 GitHub Issues 的任务队列，claim/<n> 分支提交实现防竞争认领
- 支持 Claude Code / Codex / Antigravity 等读取 CLAUDE.md/AGENTS.md 的 agent 切换
- Android 应用 Boss 供手机端一键应答 decision card

## 适用场景

- 多个编码 agent 共享同一任务队列与项目记忆
- 定时让 agent 无人值守自动完成下一个任务
- 手机上一键处理 agent 提出的决策请求
- 集中管理个人所有代码仓库的分支规则与落地策略

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: **The open-source core for your personal AI Brain.** One private Git repo (your **Brain**, or command center) that r
> L43: A personal Brain (command center) for working with AI agents (Claude Code, Codex, Antigravity, others), on code and
> L81: You don't need a custom orchestrator, database, or always-on server to run autonomous agents. Everything an agent n

## 星数曲线

```mermaid
xychart-beta
    title "outer-loop/brain-core 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-18 15 → 2026-12-20 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6ccc17990455` · [字段定义](../../DATASET.md)*
