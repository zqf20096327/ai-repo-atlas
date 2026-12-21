# renezander030/agentic-task-system

⭐ 19 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/renezander030/agentic-task-system) · [官网](https://www.npmjs.com/package/@reneza/ats-cli) · 个人维护

**把已有任务系统变成 agent 上下文记忆的 CLI + MCP 服务器**

ats 是一个 MCP 服务器与 CLI，读取用户已维护的任务系统（TickTick、Notion、GitHub、Obsidian、Airtable 等）作为 AI agent 的上下文来源：跨源检索经 RRF 融合并保留出处，写入走补丁语义与幂等键，可回滚。含两层：任务层记录留在原后端（后端始终为权威数据源）；知识图谱层 ats kg 由 agent 提案三元组、人工批准后入库，支持时间有效性查询。推荐搭配 Graphiti（服务器）与 LadybugDB（嵌入式）作图引擎。面向使用 Claude Code、Cursor 等 MCP 客户端的开发者。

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

- RRF 融合的多源检索，每条结果携带出处与置信度判定
- 人工批准的知识图谱层：agent 提案、人类 ratified、append-only
- 补丁语义写入：--if-match 内容哈希、幂等键、before-image 回滚
- 适配器而非迁移：原任务应用始终为权威记录

## 适用场景

- 让编码 agent 跨 TickTick/Notion/GitHub 检索任务与决策上下文
- 把 agent 从会议、任务、仓库中提炼的事实经人工审核沉淀为知识图谱
- 团队任务系统中为多个 agent 提供可追溯的任务交接与执行记录

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10: `ats` is an **MCP server and CLI that keeps AI-agent context in the task systems you already maintain** — TickTick,
> L14: **Two layers, one CLI: tasks and a knowledge graph.** The task layer is record-based on purpose — every entry lives

## 星数曲线

```mermaid
xychart-beta
    title "renezander030/agentic-task-system 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-21"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-22 18 → 2026-12-21 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `72d11100c623` · [字段定义](../../DATASET.md)*
