# membaseai/membase

⭐ 222 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/membaseai/membase) · [官网](https://membase.com) · 组织维护

**AI agent 的记忆层：SDK、CLI 与 MCP 服务器**

为 AI agent 提供统一记忆层的开发者套件：Python/TypeScript 客户端、`membase` 命令行和 MCP 服务器。用户可添加事实、文档、网页及 Claude/ChatGPT 聊天导出到同一记忆，支持按 Memory 分组、搜索与提问，并可让多个 AI 客户端通过 SDK 或 MCP 读取同一份记忆。记忆可存于 Membase 托管账户（需 MEMBASE_API_KEY），也可用 `membase-ai[local]` 在本机运行（需 OPENAI_API_KEY）。README 列出 LoCoMo 93.1% 等基准数字；MIT 许可。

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

- Python/TypeScript SDK、`membase` CLI 与 MCP 服务器三种接入方式
- 托管与本地（`membase-ai[local]`）两种记忆存储模式
- 提供 Claude、ChatGPT、Cursor、Codex、Gemini CLI、OpenCode、Cline 等客户端的 MCP 接入说明
- README 给出 LoCoMo/LongMemEval_S/DMR 基准结果与 token 用量数字

## 适用场景

- 为多模型工作流维护一份跨工具共享的长期记忆
- 把 Claude/ChatGPT 聊天记录导入统一记忆并供其他 agent 检索
- 通过 MCP 在 Claude Code、Cursor 等客户端中读写记忆
- 本地运行记忆引擎避免数据离开本机

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Membase is the memory layer for AI agents. It keeps one memory for everything you and your agents
> L29: This repository is the developer side: Python and TypeScript clients, the `membase` command line

## 星数曲线

```mermaid
xychart-beta
    title "membaseai/membase 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-23"]
    y-axis "stars" 136 --> 229
    line [143, 144, 146, 154, 164, 176, 197, 198, 205, 209, 215, 222, 222]
```

2026-11-24 143 → 2026-12-23 222（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `97ca8409ac02` · [字段定义](../../DATASET.md)*
