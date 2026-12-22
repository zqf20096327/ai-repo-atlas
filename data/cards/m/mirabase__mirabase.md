# mirabase/mirabase

⭐ 1,092 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护

**AI agent 与团队的上下文系统：文件、知识与记忆编译为带引用的上下文包**

面向 AI agent 的开源上下文系统（Apache-2.0）：一个引擎在同一数据上维护版本化文件系统、可搜索知识库与长期记忆，Context Compiler 按任务在 token 预算内返回一条带引用的上下文包，记忆随文件变更在后台更新并关联来源版本与句子。Claude Code、Codex、Cursor 等 MCP 客户端共享同一 Space，应用经 REST API 或 TypeScript/Python/Go SDK 接入，可自托管（Docker）或使用 Mirabase Cloud 托管服务；提供从 Mem0、Zep、Letta 等系统迁移数据的 CLI 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Context Compiler 按任务在 token 预算内返回带引用的上下文包
- 版本化文件系统：每次变更生成不可变版本，可 diff 与回滚
- 长期记忆引用来源版本与句子，文件变更时后台更新
- 提供 REST API、TypeScript/Python/Go SDK 与 MCP server，多种框架集成包

## 适用场景

- 让多个 coding agent（Claude Code/Codex/Cursor）共享同一份文件、知识与记忆
- 为 agent 任务生成带引用、受 token 预算约束的上下文
- 自托管 agent 记忆与知识层，保留完整数据控制权
- 从 Mem0/Zep/Letta 等记忆系统一键迁移数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is an open-source context system for AI agents: everything you need to give your agents better context.**
> L92: Mirabase is an open-source context system for AI agents, licensed under Apache-2.0: one engine keeps a versioned fi
> L119:  Where should Mirabase run? On your machine (Docker) → Local starter: Let Claude Code or Codex set it up for you /

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 1193
    line [78, 91, 113, 149, 189, 243, 311, 472, 641, 914, 1036, 1092]
```

2026-12-10 78 → 2026-12-22 1,092（+1,014）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `323b61d37fa5` · [字段定义](../../DATASET.md)*
