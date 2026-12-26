# aetna000/atmem

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/aetna000/atmem) · [官网](https://atmem.ai) · 个人维护

**给 AI agent 团队提供可控共享记忆库：检索、投毒拦截与读取审计**

为多个编码 agent（Claude Code、Codex、Gemini CLI、Copilot、Cursor 等）提供单一共享记忆存储：内置本地 nomic-embed-text 语义检索模型，无需 API key；每个 agent 有独立密钥与访问规则，每次读取生成签名的 Context Receipt；发现被投毒记忆时用 incident 命令追溯所有读取过该记忆的会话并将其从检索中隔离（hold/freeze），支持 release 恢复。提供 MCP 服务器、CLI 与兼容 Mem0 的 Python API；数据默认本地 SQLite 加密存储，团队可用 Postgres/pgvector/Qdrant 后端及 atmem.ai 账户。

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

- 兼容 Mem0 的 Python API（更换 import 即迁移）与 MCP 服务器、CLI 接入
- incident 命令基于 Context Receipt 追溯投毒记忆的所有副本并隔离/冻结，可 release 恢复
- 本地运行 nomic-embed-text 模型做语义检索，数据默认本地 SQLCipher 加密
- 以只读方式连接各编码 agent 的会话历史文件，提供 session 搜索与密钥脱敏

## 适用场景

- 多个编码 agent 之间共享项目记忆，避免重复说明项目背景
- 发现可疑记忆后追溯它被哪些 agent 读到并全部隔离
- 审计每个 agent 被展示了哪些记忆及读写记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  AtMem gives Claude Code, Codex, Gemini CLI, Copilot, Cursor and your own agents one memory: better recall than Mem0
> L211: - **Your agents' tools.** An MCP server (`atmem mcp`), the CLI, a Python API
> L22:  90.5% right session ranked first (Mem0 with the same model: 86.7%). 144 of 144 poisonings fully contained (Mem0 67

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2a230a8b0734` · [字段定义](../../DATASET.md)*
