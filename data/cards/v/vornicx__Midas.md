# vornicx/Midas

⭐ 14 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/vornicx/Midas) · [官网](https://midas.archic.es/) · 个人维护

**给长周期 AI agent 的本地优先、可溯源、无 LLM 摄取的记忆层**

为 AI 编码助手等 agent 提供本地记忆层：摄取时不调用 LLM（声明 $0/条消息、数据不出本机），召回返回逐字来源回合而非改写摘要。关键机制包括类型化信念修订（旧值被取代而非堆积）、选择性遗忘、以及 provenance guard——禁止 agent 依据过期或未确认的记忆执行外部或破坏性操作。形态为 Python SDK、MCP server 与 CLI，一个 SQLite 文件可被多个客户端共享。作者声明按设计不做全对话聚合/摘要，并以 BENCHMARKS.md 提供可复现评测。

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

- 0 LLM 摄取、$0、无数据外发，召回返回逐字来源回合
- provenance guard 阻止基于过期/未确认记忆的破坏性外部操作
- midas init 一条命令接入 Claude Code、Cursor 等 10 个 MCP 客户端共享同一记忆
- 支持从 CLAUDE.md/cursorrules/Mem0/Zep 及 Claude、Codex 原生记忆导入

## 适用场景

- 让编码 agent 跨会话记住决策、约定与已修 bug
- 多个 MCP 客户端共享同一份实时记忆
- 通过 guard 与 memory_state 查询控制破坏性操作的安全性
- 将已有 CLAUDE.md/cursorrules 规则导入为可召回记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The local memory layer for long-horizon AI agents — remembers across sessions, keeps what's current, and won't act 
> L124: ## Connect it to your coding agent
> L191: Midas is a standard MCP server: point any client at the **`midas-mcp`** command. It uses the shared store

## 星数曲线

```mermaid
xychart-beta
    title "vornicx/Midas 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `590fe5887968` · [字段定义](../../DATASET.md)*
