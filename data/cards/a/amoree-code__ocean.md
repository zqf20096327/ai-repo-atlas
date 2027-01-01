# amoree-code/ocean

⭐ 13 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/amoree-code/ocean) · [官网](https://amoree-code.github.io/ocean/) · 个人维护

**为多个 AI 编码客户端提供共享记忆、任务与上下文的本地运行层**

Ocean 是一个本地优先的 AI 工作运行层：将项目、任务、决策、会话与记忆以纯文件形式存储在本机私有工作区，通过内置 MCP server 与 hooks 接入 Claude Code、Codex、Gemini CLI、Cursor、OpenCode 等客户端，使各客户端读取同一份任务文件与记忆索引。机制包括分层上下文打包、会话录制与 handoff 续接包、带验证器的守护循环，以及需人工审批的记忆提案流程。无托管服务、无账号，完全离线运行；仅支持 macOS/Linux 完整功能，Node.js 22.16+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 将同一工作区接入多个 AI 客户端，任务可在客户端间续接
- 共享记忆支持全文与向量搜索，写入需哈希审计与人工审批
- 会话录制与六部分 handoff 包支持跨会话/跨客户端交接
- ocean clients apply 一条命令接入全部已装客户端，可日志化回滚

## 适用场景

- 在 Claude Code 与 Codex 之间切换而不丢失任务上下文
- 让多个 agent 客户端共享项目规则与经验记忆
- 为重复 agent 运行设置验证器、运行上限与 token 预算

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: Ocean is a **local-first operating layer for AI work**. It gives Claude, Codex, Gemini, Qwen,
> L15: client through one runtime, with no hosted service in between.
> L127: |🔌 **One-command client setup**|`ocean clients apply` wires MCP and hooks into every installed client, journaled a

## 星数曲线

```mermaid
xychart-beta
    title "amoree-code/ocean 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-24 10 → 2027-01-01 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e75d26409b8c` · [字段定义](../../DATASET.md)*
