# professorpalmer/Puppetmaster

⭐ 495 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/professorpalmer/Puppetmaster) · 个人维护

**为 agent 编排提供持久化控制平面：任务分发给独立 worker 并落库**

Puppetmaster 将工程任务作为持久化作业运行：接收 agent 提交的任务后启动独立子进程 worker，将任务路由到模型，并把带类型的结果存入 SQLite，支持事后查看、恢复作业或无模型成本地读取结果。提供 MCP 工具安装（setup 命令）、CLI、实时作业看板 Dashboard 与手机端查看；通过 adapter 机制接入任意 harness/CLI 或 provider API（无 agent CLI 时内置 agentic 适配器仅需 provider API key），含预算限制与模型路由策略。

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

- 持久化作业：结果存 SQLite，可检查/恢复/离线读取，无模型成本
- worker 扇出与模型路由策略（router policies + model registry）
- 以 MCP 工具/rules/hooks 形式接入现有 agent 工具
- 预算限制（Budgets）与并发会话/worktree 支持

## 适用场景

- 让多个 agent CLI worker 并行完成代码审查与实现任务
- 长时间运行的作业中断后恢复并复用已产生结果
- 按成本策略路由模型并控制 agent 集群的开销

## 场景标签

`代码审查` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: Puppetmaster runs engineering work as durable jobs. It is universal for any harness or CLI, or a plain provider API.
> L10: Your agent gives Puppetmaster a task. Puppetmaster starts independent workers, routes each task to a model, and sto
> L18: puppetmaster setup               # installs MCP tools, rules, and hooks

## 星数曲线

```mermaid
xychart-beta
    title "professorpalmer/Puppetmaster 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 475 --> 496
    line [476, 477, 480, 481, 482, 484, 485, 487, 488, 489, 491, 492, 493, 494, 495, 495]
```

2026-11-18 476 → 2026-12-17 495（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c9c53b8b02c3` · [字段定义](../../DATASET.md)*
