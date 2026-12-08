# membaseai/membase

⭐ 164 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/membaseai/membase) · [官网](https://membase.com) · 组织维护

**为 AI agent 提供统一记忆层的 SDK、CLI 与 MCP 服务器**

Membase 面向 AI agent 场景提供记忆层：用户和 agent 写入一次事实、文档、网页或聊天导出，所有接入的 AI 通过 SDK 或 MCP 读取同一份记忆，避免每次更换模型或工具时重复说明背景。本仓库为开发者侧组件，包含 Python 与 TypeScript 客户端、membase 命令行和 MCP 服务器；记忆可存放在托管账户，也可通过 membase-ai[local] 本地存储。写入即时受理并在后台学习，另给出 LoCoMo/LongMemEval_S/DMR 基准数值。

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

- 提供 Python/TypeScript SDK、membase CLI 与 MCP 服务器
- 支持托管、进程内本地与 HTTP 本地三种存储方式
- 通过 MCP 接入 Claude Code、Cursor、Codex、Gemini CLI、Cline 等客户端
- 自述 LoCoMo 93.1%、LongMemEval_S 92.6%、DMR 92.2% 基准结果

## 适用场景

- 为 AI agent 添加可跨工具共享的长期记忆
- 把 Claude/ChatGPT 聊天导出汇入统一记忆库
- 让不同模型和客户端读写同一份项目记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: Membase is the memory layer for AI agents. It keeps one memory for everything you and your agents
> L28: This repository is the developer side: Python and TypeScript clients, the `membase` command line

## 星数曲线

```mermaid
xychart-beta
    title "membaseai/membase 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 141 --> 166
    line [143, 144, 146, 154, 164, 164]
```

2026-11-22 143 → 2026-12-08 164（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8a04ee713063` · [字段定义](../../DATASET.md)*
