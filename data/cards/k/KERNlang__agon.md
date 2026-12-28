# KERNlang/agon

⭐ 17 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/KERNlang/agon) · [官网](https://kernlang.com/agon) · 个人维护

**多 AI 编码引擎竞争协作的终端编排 CLI**

TypeScript 编写的终端 REPL，将任务分发给多个 AI 编码引擎：竞争模式下同一任务在隔离 git worktree 中并行实现，胜出补丁自动合入当前分支；协作模式提供 brainstorm、synthesis、tribunal、council 等多引擎讨论形态。内置 Glicko-2 评分系统（Cesar）跟踪各引擎历史表现，并按任务类型将后续任务路由给评分最高的引擎。需要 Node.js 22+、git 仓库及至少一个受支持的 AI CLI 或 API key；可选 Python 3.10+ 解锁语义功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一任务在隔离 git worktree 中多引擎竞速，胜者自动应用
- Glicko-2 评分持续追踪引擎表现并驱动任务路由
- brainstorm/tribunal/council 等多引擎讨论与共识模式
- forge/speculate/synthesis 等不同胜者挑选机制

## 适用场景

- 让多个 AI 引擎竞争实现同一功能，择优合入
- 架构决策前组织多引擎辩论并形成共识
- 对 AI 写的代码做多引擎审查与缺陷检测
- 长时间无人值守地驱动任务队列到完成

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: **The multi-AI orchestration CLI — engines compete to build, collaborate to think.**
> L12: Agon AI puts the world's best AI engines on your software engineering problems two ways. They **compete** on implem
> L38: - At least one supported AI CLI installed globally (e.g., Claude Code, Codex, Antigravity) or an API key for API-ba

## 星数曲线

```mermaid
xychart-beta
    title "KERNlang/agon 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `6235d5665025` · [字段定义](../../DATASET.md)*
