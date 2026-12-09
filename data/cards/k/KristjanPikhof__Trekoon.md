# KristjanPikhof/Trekoon

⭐ 10 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/KristjanPikhof/Trekoon) · [官网](https://www.npmjs.com/package/trekoon) · 个人维护

**AI agent 与人共享任务图的执行工作流 CLI 任务管理器**

基于 Bun 的 CLI 工具，围绕 AI agent 与人类共享的任务图组织执行流程：agent 将达成一致的计划存入仓库并生成 epic ID，lead 角色将任务分配给 worker 或自行执行，worker 按验证标准提交修订与证据，lead 审核后关闭 epic。看板在本地运行，追踪数据使用每个仓库一个 gitignored SQLite 数据库，跨 Git worktrees 共享；支持 epic 查看、导出为 Markdown 及通过 epic ID 在其他会话恢复工作。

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

- lead/worker 角色分工的任务分配与证据审核机制
- 计划以 epic 形式保存于仓库，可通过 epic ID 跨会话恢复
- 本地看板展示任务简报、负责人与阻塞项，支持任务/epic 会话内提问
- 每仓库一个 gitignored SQLite 数据库，跨 Git worktrees 共享

## 适用场景

- 让 AI agent 按既定计划执行功能并提交证据供审核
- 在多个聊天会话中通过 epic ID 接续未完成的工作
- 在本地看板上跟踪任务状态、负责人与阻塞项

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Trekoon helps an AI agent take a feature from an agreed plan to a reviewed result. You describe what someone should 
> L32: The lead assigns each ready task to a worker or takes it directly. The worker claims the assignment and submits a s
> L44: The board runs locally. The tracker uses one gitignored SQLite database per repository, shared across its Git workt

## 星数曲线

```mermaid
xychart-beta
    title "KristjanPikhof/Trekoon 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-09 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b485ad022f63` · [字段定义](../../DATASET.md)*
