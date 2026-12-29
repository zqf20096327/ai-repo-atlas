# aetna000/atmem

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/aetna000/atmem) · [官网](https://atmem.ai) · 组织维护

**给多个 AI 编码代理共享同一份可治理的本地记忆库**

AtMem 以 Python 包、CLI 和 MCP 服务器形式提供共享记忆层：多个编码代理（Claude Code、Codex、Gemini CLI、Copilot 等）通过 `atmem history connect` 接入同一记忆存储，每个代理获得独立密钥与访问规则，每次读取生成签名 Context Receipt。内置本地嵌入模型做语义检索，无需 API key；记忆存于加密 SQLite，可选 Postgres/pgvector/Qdrant 后端。提供 incident 流程按收据追溯并冻结被污染的记忆，可撤销恢复。跨设备共享需 atmem.ai 账户，默认关闭。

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

- 每次读取签发 Context Receipt，可追溯污染记忆的传播路径并冻结
- 内置本地 nomic-embed-text 模型，语义检索无需 API key，数据加密在本地
- 提供与 Mem0 兼容的 Python API（改 import 即切换）及 MCP 服务器、CLI
- 只读读取各代理会话文件，支持按项目/工作区控制可见范围

## 适用场景

- 多个编码代理共享项目背景，避免重复向每个工具解释
- 发现某条错误记忆后一键定位所有读过它的代理并隔离
- 审计团队各代理实际读取和写入了哪些记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  AtMem gives Claude Code, Codex, Gemini CLI, Copilot and your own agents one memory: better recall than Mem0 out of 
> L221: - **Your agents' tools.** An MCP server (`atmem mcp`), the CLI, a Python API
> L148: No API key, vector database or service needed: `search` ranks by meaning with

## 星数曲线

```mermaid
xychart-beta
    title "aetna000/atmem 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-18", "2026-12-29"]
    y-axis "stars" 15 --> 28
    line [16, 17, 27, 27]
```

2026-11-30 16 → 2026-12-29 27（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f22add719527` · [字段定义](../../DATASET.md)*
