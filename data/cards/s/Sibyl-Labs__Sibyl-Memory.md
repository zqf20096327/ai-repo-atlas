# Sibyl-Labs/Sibyl-Memory

⭐ 202 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Sibyl-Labs/Sibyl-Memory) · [官网](https://sibyllabs.org/products/memory) · 组织维护

**给 AI agent 提供基于文件的长期记忆基础设施（五件套）**

五个 PyPI 包组成的插件家族：本地 SDK、CLI、MCP server、Hermes 适配器与 LangGraph BaseStore。记忆以单个 SQLite 文件形式存于 agent 所在机器，采用 HOT/WARM/COLD/REFERENCE/ARCHIVE 五层架构与 FTS5 全文检索，不使用向量数据库或嵌入模型。使用需通过 `sibyl init` 激活账号并持有服务端签名的 entitlement，离线最多可用 14 天；免费层有容量上限，Pro 层解锁自学习、记忆 linter 与自动保存/瘦身。平台支持 Linux、macOS 与 WSL2 下的 Windows。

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

- SQLite + FTS5 的文件式记忆，无向量数据库、无嵌入模型
- 五层架构（HOT/WARM/COLD/REFERENCE/ARCHIVE），实体唯一性由 UNIQUE 约束在 schema 层强制
- 通过 MCP server 接入 Claude Code、Codex、Cursor、Continue 等客户端
- 提供 LongMemEval Oracle 基准成绩与复现脚本 memory-bench-kit

## 适用场景

- 为基于 MCP 的编码 agent 提供跨会话长期记忆
- 作为 LangGraph 应用的 BaseStore 持久化跨线程状态
- 在会话结束时保存决策、实体与待办，下次会话召回
- 测量并瘦身 CLAUDE.md/AGENTS.md 等上下文文件的历史堆积

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L27: `sibyl-memory-client` is a local-first agentic memory SDK. SQLite-backed, five-tier hierarchical schema, FTS5 searc
> L31: The other four packages ride on top: `sibyl-memory-cli` for activation and tier management, `sibyl-memory-hermes` f
> L44: |`sibyl-memory-mcp`|PyPI|MCP server. Wraps the local SQLite + FTS5 memory engine and exposes it to MCP-compatible a

## 星数曲线

```mermaid
xychart-beta
    title "Sibyl-Labs/Sibyl-Memory 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-13", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 197 --> 203
    line [198, 199, 200, 201, 200, 201, 202, 202]
```

2026-12-03 198 → 2027-01-01 202（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7ee00c150a75` · [字段定义](../../DATASET.md)*
