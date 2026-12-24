# mirabase/mirabase

⭐ 1,290 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护

**给 AI agent 提供版本化文件、知识与记忆的上下文系统**

开源的 agent 上下文系统：Context Compiler 将版本化文件、可搜索知识库与长期记忆编译为每个任务一份带引用、受 token 预算约束的 context pack。文件每次变更生成不可变版本，记忆在后台随文件更新并引用来源版本与句子；Claude Code、Codex、Cursor 等 MCP 客户端共享同一 Space，应用经 REST API 或 TypeScript/Python/Go SDK 访问。可自托管（Docker）或使用 Mirabase Cloud，Apache-2.0 许可。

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

- Context Compiler 按任务输出带引用、受 token 预算约束的 context pack
- 文件系统、知识库与长期记忆建在同一数据上，文件变更时记忆后台更新
- MCP 服务器、CLI 与 TS/Python/Go SDK，各具独立权限
- 提供从 Mem0、Zep、Letta、Hindsight 等系统迁移数据的 @mirabase/migrate 工具

## 适用场景

- 让团队多个 agent 共享同一份文件、知识与记忆，交接时上下文不丢失
- 为 agent 检索带引用的上下文以降低 token 消耗
- 将 Obsidian 笔记库导入为版本化文件供 agent 搜索
- 从其他记忆系统迁移已有的记忆与会话数据

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is an open-source context system for AI agents: everything you need to give your agents better context.**
> L94: Mirabase is an open-source context system for AI agents, licensed under Apache-2.0: one engine keeps a versioned fi
> L103: - **Context Compiler.** One call returns the cited passages and memories a task needs within its token budget: on 

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 1411
    line [78, 91, 113, 149, 189, 243, 311, 472, 641, 914, 1036, 1092, 1218, 1290]
```

2026-12-10 78 → 2026-12-24 1,290（+1,212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cdb6adca8ff2` · [字段定义](../../DATASET.md)*
