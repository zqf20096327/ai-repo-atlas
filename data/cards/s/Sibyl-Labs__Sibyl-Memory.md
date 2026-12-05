# Sibyl-Labs/Sibyl-Memory

⭐ 199 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Sibyl-Labs/Sibyl-Memory) · [官网](https://sibyllabs.org/products/memory) · 组织维护

**为 AI agent 提供本地文件式长期记忆的插件族**

Sibyl Labs 出品的一组五个 PyPI 包：本地记忆 SDK、CLI、MCP 服务器、Hermes 适配器和 LangGraph BaseStore。基于 SQLite 五层分层架构（HOT/WARM/COLD/REFERENCE/ARCHIVE）与 FTS5 搜索，不依赖向量数据库或嵌入模型，记忆数据保留在本地。需要注册账号并通过服务端签名授权（entitlement）使用记忆工具，免费档有容量上限，Pro 档开放自学习、记忆 linter 与自动保存/瘦身功能。支持 Linux、macOS 与 Windows WSL2。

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

- SQLite + FTS5 五层分层记忆架构，无向量数据库与嵌入模型
- 通过 MCP 服务器接入 Claude Code、Codex、Cursor、Continue 等客户端
- 提供 LangGraph BaseStore 适配器与 Hermes Agent 集成包
- 会话保存（save）与上下文文件瘦身（debloat）功能，含自动保存策略

## 适用场景

- 给 MCP 兼容的 coding agent 添加跨会话长期记忆
- 在 LangGraph 应用中作为持久化 BaseStore
- 本地保存 agent 会话决策与实体记录供后续召回
- 自动精简 CLAUDE.md/AGENTS.md 等累积的上下文文件

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L27: `sibyl-memory-client` is a local-first agentic memory SDK. SQLite-backed, five-tier hierarchical schema, FTS5 searc
> L31: The other four packages ride on top: `sibyl-memory-cli` for activation and tier management, `sibyl-memory-hermes` f
> L44: |`sibyl-memory-mcp`|PyPI|MCP server. Wraps the local SQLite + FTS5 memory engine and exposes it to MCP-compatible a

## 星数曲线

```mermaid
xychart-beta
    title "Sibyl-Labs/Sibyl-Memory 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 171 --> 201
    line [175, 173, 174, 175, 176, 177, 182, 188, 190, 191, 193, 197, 198, 199, 199]
```

2026-11-02 175 → 2026-12-05 199（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5486ae03cdb3` · [字段定义](../../DATASET.md)*
