# marcusquinn/aidevops

⭐ 488 · Shell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**给 AI 编码 agent 的多 harness DevOps 运行层**

aidevops.sh 是一个 MIT 许可的开源 AI DevOps 框架，作为跨 harness 的操作层运行：自带 OpenCode 原生插件，并为 Claude Code、Codex CLI、Gemini CLI 等 10+ AI 编码 harness 提供接入。机制包括按需加载领域指南与 MCP 服务器、provider 中立的 simple/standard/thinking 分层路由、Git worktree 隔离的并行 agent 会话、仓库内任务与跨会话记忆、secrets 不入聊天日志，以及 Pulse 无人值守调度与 worker 分发。提供 CLI、brew/源码安装与 /onboarding 向导。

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

- 跨 10+ AI 编码 harness 的共享操作层，setup 自动检测并注册
- Git worktree 隔离交互会话与 headless worker，保护主分支
- 按需加载 MCP 与领域指南以降低 token 消耗
- Pulse 每 2 分钟调度，按标签向仓库分发无头 worker

## 适用场景

- 让 AI 编码 agent 的改动经校验、审查后合并发布
- 多模型多账号池自动轮换以避开限速
- 对多个本地仓库运行定时例行任务与无人值守监督

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: framework and multi-harness operating layer — shipping a native
> L84: |**Harness lock-in**|Rules, prompts, and hooks belong to one client and break when you switch tools|Shared operatin

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 466 --> 490
    line [468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 488]
```

2026-11-20 468 → 2026-12-19 488（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b53e4921e07f` · [字段定义](../../DATASET.md)*
