# JonasKruegerCode/SecondBrain

⭐ 14 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/JonasKruegerCode/SecondBrain) · 个人维护

**给 AI agent 的自托管持久记忆 wiki，经 MCP 存取**

自托管的 Markdown wiki 与 MCP 记忆层：用户在 Web 应用中阅读、编辑，agent 通过 MCP 服务器的 11 个修订感知工具读写同一批页面。知识以纯 Markdown 存于 Git 裸仓库，含版本历史、导入导出与备份恢复。混合检索默认词法可用，配置 OpenRouter key 后叠加 Qdrant 语义排序与 Neo4j GraphRAG，并提供基于页面出处的只读聊天。核心读写、历史与词法检索无需模型 key，需 Docker Compose v2 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供 11 个修订感知工具（Streamable HTTP 或 stdio）
- Git 裸仓库存储 Markdown，支持导入导出、同步与备份恢复
- 混合检索：词法即开即用，可选 Qdrant 语义与 Neo4j GraphRAG
- 无模型 key 时核心功能可用，OpenRouter key 仅解锁语义检索与聊天

## 适用场景

- 让 Claude 等 MCP agent 跨会话记住项目决策与经验
- 自托管个人知识库并保持 Markdown/Git 可迁移
- 给团队 wiki 加上 agent 可检索的语义与图检索

## 场景标签

`知识库管理` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L42: - **An MCP server for agents.** Streamable HTTP or stdio, 11 revision-aware tools
> L63: One command installs the complete stack — web app, REST backend, MCP server,
> L95: An **OpenRouter API key** (set `OPENROUTER_API_KEY` in `.env`) enables two extra

## 星数曲线

```mermaid
xychart-beta
    title "JonasKruegerCode/SecondBrain 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `06db97828b6e` · [字段定义](../../DATASET.md)*
