# aetna000/atmem

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/aetna000/atmem) · [官网](https://atmem.ai) · 个人维护

**给多 AI 编码代理提供共享记忆与治理控制的工具**

AtMem 为 Claude Code、Codex、Gemini CLI、Copilot 等编码代理提供单一共享记忆层：本地加密存储（SQLCipher/SQLite），内置 nomic-embed-text 本地嵌入模型做语义检索，无需 API key。关键机制包括每个代理独立密钥与访问规则、每次读取签署 Context Receipt、中毒记忆的一次命令召回冻结（incident hold/freeze）以及会话历史搜索。通过 MCP 服务器、CLI 与兼容 Mem0 的 Python API 提供。Windows 提供安装包，也可 pip 安装。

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

- 每个代理独立密钥、访问规则与签名 Context Receipt
- 中毒记忆一键查找、冻结与恢复（incident/release）
- 本地 nomic-embed-text 模型做语义检索，无需 API key
- MCP 服务器 + CLI + Mem0 兼容 Python API

## 适用场景

- 多个编码代理共享同一项目记忆，避免重复解释项目背景
- 发现错误记忆后一键从所有代理中隔离并冻结
- 审计每个代理读取过哪些记忆
- 搜索并查询各代理的历史会话记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  AtMem gives Claude Code, Codex, Gemini CLI, Copilot and your own agents one memory: better recall than Mem0 out of 
> L38: |**1. Better recall**|Gives agents the memories they need to act, not just to answer. Learned semantic search is bu
> L221: - **Your agents' tools.** An MCP server (`atmem mcp`), the CLI, a Python API

## 星数曲线

```mermaid
xychart-beta
    title "aetna000/atmem 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-16", "2026-12-18", "2026-12-27"]
    y-axis "stars" 14 --> 28
    line [15, 16, 17, 27, 27]
```

2026-11-28 15 → 2026-12-27 27（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8824691a0c38` · [字段定义](../../DATASET.md)*
