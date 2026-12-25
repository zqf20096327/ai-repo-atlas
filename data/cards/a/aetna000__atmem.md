# aetna000/atmem

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/aetna000/atmem) · [官网](https://atmem.ai) · 个人维护

**为多 agent 团队提供本地加密共享记忆与投毒记忆处置**

以 Python 包、CLI 与 MCP 服务器形式提供的 agent 共享记忆层：将编码 agent 的会话历史索引为可检索记忆，内置本地 nomic-embed-text 模型做语义检索（无需 API key），每次读取签发 Context Receipt 以支持按记录追踪所有接触过某条记忆的 agent；提供 incident 命令对投毒记忆执行 hold/freeze/release，支持每 agent 密钥与访问规则。默认数据存于本机 SQLCipher 加密 SQLite，另提供 Postgres/pgvector/Qdrant 后端与可选 AtMem.ai 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置本地嵌入模型（nomic-embed-text v1.5，ONNX Runtime），检索无需 API key
- Context Receipt 记录每次读取，支持投毒记忆的追踪、hold 与 freeze
- 只读接入 Claude Code/Codex/Gemini CLI/Copilot/Cursor 等会话文件并做密钥脱敏
- 提供 MCP 服务器、CLI、与 Mem0 兼容的 Python API

## 适用场景

- 多个编码 agent 共享并检索过去会话中的决策与错误
- 发现并隔离在 agent 间传播的投毒记忆
- 审计每个 agent 被展示过哪些记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  AtMem gives Claude Code, Codex, Gemini CLI, Copilot, Cursor and your own agents one memory: better recall than Mem0
> L197: - **Your agents' tools.** An MCP server (`atmem mcp`), the CLI, a Python API

## 星数曲线

```mermaid
xychart-beta
    title "aetna000/atmem 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-16", "2026-12-18", "2026-12-25"]
    y-axis "stars" 14 --> 28
    line [15, 16, 17, 27, 27]
```

2026-11-26 15 → 2026-12-25 27（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e4b2f4f450a4` · [字段定义](../../DATASET.md)*
