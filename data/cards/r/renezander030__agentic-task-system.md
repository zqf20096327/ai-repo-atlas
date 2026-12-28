# renezander030/agentic-task-system

⭐ 19 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/renezander030/agentic-task-system) · [官网](https://www.npmjs.com/package/@reneza/ats-cli) · 个人维护

**为 agent 提供任务系统上下文的 MCP 服务器与 CLI**

ats 是一个 MCP 服务器和 CLI，把用户已维护的任务系统（TickTick、Notion、GitHub、Obsidian、Airtable 等）映射为统一任务契约，供 Claude Code、Cursor 等 MCP 客户端检索相关任务、笔记与决策，并在适配器支持写回时写回结果。采用适配器而非迁移架构，源后端保持权威。包含任务层与知识图谱层（ats kg，人工审核事实）。检索用 RRF 融合多分支，结果带来源溯源，写入支持补丁语义与 undo。通过 npm 安装，需 Node.js。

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

- 多源检索经 RRF 融合排序并保留来源溯源（find --explain 可查贡献）
- 写入具有幂等与并发保护：--if-match、--if-absent、--idempotency-key 与 before-image undo
- ats kg 知识图谱层：agent 提议、人工审核三元组事实，无 LLM 确定性词法问答
- 可选稠密检索：TickTick 适配器可搭配 Qdrant 与 Ollama

## 适用场景

- 让编码 agent 在 TickTick/Notion/GitHub 中检索项目上下文并回写结果
- 为跨工具工作的 agent 建立任务级记忆与类型化交接链接
- 沉淀经人工审核的事实知识并按时间点查询
- 用 ats undo 与操作账本审计 agent 的写入行为

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L10: `ats` is an **MCP server and CLI that keeps AI-agent context in the task systems you already maintain** — TickTick,
> L14: **Two layers, one CLI: tasks and a knowledge graph.** The task layer is record-based on purpose — every entry lives
> L40: - **Retrieval state is derived, not canonical.** Core keeps a five-minute corpus cache by default. Dense retrieval 

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/agentic-task-system 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-29 19 → 2026-12-28 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c872e4d3de87` · [字段定义](../../DATASET.md)*
