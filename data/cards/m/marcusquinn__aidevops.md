# marcusquinn/aidevops

⭐ 493 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**给 AI 编码用户的多 harness DevOps 运行层：自动化从意图到交付**

aidevops.sh 是开源（MIT）的 AI DevOps 框架与多 harness 操作层，含 17 个主 agent、2,350+ 子 agent、3,150+ 助手脚本和 110+ 斜杠命令。它为 OpenCode 提供原生插件，并适配 Claude Code、Codex CLI、Gemini CLI 等多种编码工具。机制上按任务加载领域指南与 MCP 服务、分 simple/standard/thinking 三档路由模型、在隔离 Git worktree 中运行交互会话与后台 worker，任务与记忆存于仓库本地。安装支持 Homebrew 与源码运行。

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

- 跨 OpenCode、Claude Code、Codex CLI 等 10+ AI 编码 harness 的共享操作层
- simple/standard/thinking 分层路由以控制 token 消耗
- 每个任务与 worker 使用隔离 Git worktree，保护主分支
- 任务、计划、决策与跨会话记忆保存在仓库内

## 适用场景

- 把 AI 编码助手的输出推进到经过验证的交付结果
- 在多个 AI 编码工具之间保持统一的工作流与记忆
- 让多个 agent 并行工作而不互相覆盖主分支代码

## 场景标签

`工作流自动化` `代码审查` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L6: framework and multi-harness operating layer — shipping a native
> L56: - Route work across provider-neutral `simple`, `standard`, and `thinking` tiers
> L84: |**Harness lock-in**|Rules, prompts, and hooks belong to one client and break when you switch tools|Shared operatin

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 477 --> 494
    line [478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 489, 490, 491, 492, 493]
```

2026-12-03 478 → 2027-01-01 493（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a4db7d196446` · [字段定义](../../DATASET.md)*
