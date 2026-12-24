# mirabase/mirabase

⭐ 1,290 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护 · 中文 README

**给 AI agent 提供精确上下文的检索与记忆系统**

开源（Apache-2.0）的 AI agent 上下文系统：一个引擎在相同数据上维护版本化文件系统、可搜索知识库与长期记忆，Context Compiler 按任务在 token 预算内返回带引用的上下文包。文件变更后后台更新记忆，每条记忆标注来源版本与句子；Claude Code、Codex、Cursor 等 MCP 客户端共享同一 Space，应用经 REST API 或 TS/Python/Go SDK 接入。可 Docker 自托管，也提供同引擎的 Mirabase Cloud 托管服务与从 Mem0、Zep、Letta 等迁移数据的工具。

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

- Context Compiler 按任务生成带引用、受 token 预算约束的上下文包
- 版本化文件系统支持 diff/revert，记忆随文件变更后台更新并引用来源
- 经 MCP、CLI、SDK 与多类 agent 工具及框架集成
- 提供 @mirabase/migrate 从 Mem0/Zep/Letta 等导入记忆与文档

## 适用场景

- 让多个 coding agent 共享同一份文件、知识与记忆上下文
- 减少传给 LLM 的输入 token 同时保持回答准确率
- 将 Obsidian 笔记库导入为可被 agent 搜索的版本化文件
- 把其他记忆系统的数据迁移到统一上下文层

## 场景标签

`Agent 记忆` `知识库管理` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is an open-source context system for AI agents: everything you need to give your agents better context.**
> L94: Mirabase is an open-source context system for AI agents, licensed under Apache-2.0: one engine keeps a versioned fi
> L100: - **File system.** Every change creates an immutable version that agents can diff and revert, on main or on a bran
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `930056ef463b` · [字段定义](../../DATASET.md)*
