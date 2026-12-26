# aetna000/atmem

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/aetna000/atmem) · [官网](https://atmem.ai) · 组织维护

**为多个 AI 编码 agent 提供带治理的共享记忆层**

AtMem 是一个本地加密的共享 agent 记忆系统：为 Claude Code、Codex、Gemini CLI、Copilot、Cursor 等编码 agent 提供统一记忆库，内置基于本地模型的语义检索，无需 API key。每个 agent 有独立密钥与访问规则，每次读取生成签名的 Context Receipt；通过 incident 命令可追溯并冻结被污染的记忆，用 hold 而非删除的方式恢复。提供 MCP 服务器、CLI 与 Python API，记忆存于本地 SQLite（SQLCipher 加密），团队场景可启用 Postgres/pgvector/Qdrant 后端与 atmem.ai 账户同步。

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

- 内置本地 nomic-embed-text 模型做语义检索，无需 API key，数据不出本机
- Context Receipt 记录每次读取，可一键追溯被污染记忆扩散到的所有会话
- 每 agent 独立密钥、作用域与访问规则，治理命令管理权限
- 提供 MCP 服务器、CLI、Python API 三种接入方式，兼容 Mem0 调用接口

## 适用场景

- 多个编码 agent（Claude Code/Codex/Cursor 等）共享项目知识，避免重复说明
- 发现错误记忆进入共享库后，追溯影响范围并冻结清理
- 审计各 agent 曾被展示过哪些记忆内容
- 在不联网、无 API key 的环境下为 agent 提供语义记忆检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Shared AI memory with governance
> L7:  AtMem gives Claude Code, Codex, Gemini CLI, Copilot, Cursor and your own agents one memory: better recall than Mem0
> L222: - **Your agents' tools.** An MCP server (`atmem mcp`), the CLI, a Python API

## 星数曲线

```mermaid
xychart-beta
    title "aetna000/atmem 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 14 --> 28
    line [15, 16, 17, 27, 27]
```

2026-11-27 15 → 2026-12-26 27（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `31b52283dea9` · [字段定义](../../DATASET.md)*
