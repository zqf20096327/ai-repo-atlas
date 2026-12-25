# renezander030/agentic-task-system

⭐ 19 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/renezander030/agentic-task-system) · [官网](https://www.npmjs.com/package/@reneza/ats-cli) · 个人维护

**把任务系统变成 agent 上下文层的 MCP 服务与 CLI**

ats 是一个 MCP 服务器加 CLI，将 TickTick、Notion、GitHub、Obsidian 等既有任务系统映射为统一任务契约，供 AI agent 做带来源溯源的检索与受控写回。核心机制包括 RRF 多路融合检索、五种置信度判定、--if-match 幂等写入、undo 回滚，以及 ats kg 知识图谱层（agent 提议、人工批准的三元组事实存储，默认无 LLM 无图服务器）。定位是 adapter 而非迁移：后端始终是权威记录。面向使用 Claude Code 等 MCP 客户端并已在任务系统中沉淀工作上下文的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨后端 RRF 融合检索，结果带来源溯源与置信度判定
- 写回支持 --if-match、幂等键与 undo，防重放与并发冲突
- ats kg 知识图谱层：agent 提议三元组、人工批准、可导出 Graphiti/LadybugDB
- 组合适配器一次查询融合多个任务源

## 适用场景

- 让 agent 在 TickTick/Notion/GitHub 中检索并更新任务上下文
- 为 agent 建立人工审核的事实知识图谱
- 跨会话传递任务的决策、依赖与产出链接

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L10: `ats` is an **MCP server and CLI that keeps AI-agent context in the task systems you already maintain** — TickTick,
> L14: **Two layers, one CLI: tasks and a knowledge graph.** The task layer is record-based on purpose — every entry lives
> L38: - **Retrieval state is derived, not canonical.** Core keeps a five-minute corpus cache by default. Dense retrieval 

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/agentic-task-system 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `203179328a06` · [字段定义](../../DATASET.md)*
