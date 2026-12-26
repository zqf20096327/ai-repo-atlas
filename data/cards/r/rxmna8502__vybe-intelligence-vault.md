# rxmna8502/vybe-intelligence-vault

⭐ 27 · MIT · 推送 2026-12-25 · [GitHub](https://github.com/rxmna8502/vybe-intelligence-vault) · [官网](https://rxmna8502.github.io/vybe-intelligence-vault/) · 个人维护

**面向 AI 工程师的自动更新知识库：索引 Agent/RAG/MCP 资源**

一个自更新的开源知识库，按 4 小时节奏收割并索引经模式校验的 AI Agent、RAG 架构、MCP 工具、开源权重模型与研究文献，含 5 万余条 canonical 节点（SQLite FTS5 索引）。数据与执行分离：本仓库只存 Markdown 节点与蓝图，收割、校验与查询核心在 vybe-engine。提供 npx vybe-vault sync 将 300 条栈规则注入 .cursorrules/AGENT.md/.windsurfrules，并可通过 MCP Server 接入 Claude Desktop、Cursor、Windsurf，或用 Python FastMCP 适配器查询同一数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 4 小时增量收割，JSON Schema 2020-12 门禁校验与 SHA-256 去重
- npx vybe-vault sync 将 300 条栈规则注入 .cursorrules/AGENT.md/.windsurfrules
- 零安装 MCP 集成（Node 与 Python FastMCP 适配器共享同一 SQLite FTS5 查询核心）
- 含 8 个 7 天冲刺与 6 个生产栈蓝图

## 适用场景

- 为 Cursor/Claude Desktop 等 IDE 与客户端注入经过校验的 AI 架构知识
- 检索 AI Agent、RAG、MCP 工具的经去重整理资源
- 按 7 天冲刺蓝图学习 AI 工程（Agent/RAG/LLMOps 等）
- 提交自己的 AI 工具或技能进入索引

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6:  A living, self-updating intelligence vault indexing verified AI Agents, RAG Architectures, MCP Tooling, Open-Weight
> L31: *Detects your local stack (Node/TypeScript, Python, Next.js, LangGraph, vLLM, FastMCP, etc.), fetches only the ligh

## 星数曲线

```mermaid
xychart-beta
    title "rxmna8502/vybe-intelligence-vault 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 22 --> 28
    line [23, 25, 26, 27, 27]
```

2026-11-27 23 → 2026-12-26 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `23af06406477` · [字段定义](../../DATASET.md)*
