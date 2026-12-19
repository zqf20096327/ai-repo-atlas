# mirabase/mirabase

⭐ 641 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护

**给 AI agent 提供带引用上下文的文件/知识/记忆系统**

开源的 AI agent 上下文系统：一个引擎在同一份数据上维护版本化文件系统、可检索知识库与长期记忆，Context Compiler 按任务返回带引用、受 token 预算约束的上下文包。文件每次修改生成不可变版本可 diff 回滚；记忆在后台提取并跟随源文件更新。MCP 客户端（Claude Code、Codex、Cursor 等）共享同一 Space，应用经 REST API 或 TypeScript/Python/Go SDK 访问。Apache-2.0 许可，可自托管（Docker）或使用运行同一引擎的 Mirabase Cloud。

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

- Context Compiler 按任务生成带源引用的上下文包并受 token 预算约束
- 版本化文件系统：每次修改生成不可变版本，支持 diff 与回滚
- 长期记忆引用源文件版本与句子，文件变更后后台更新
- 提供 MCP server、REST API 与 TypeScript/Python/Go SDK 及多个框架集成包

## 适用场景

- 让 Claude Code、Codex 等 agent 共享同一份文件、知识与记忆
- 文件变更后让 agent 自动获得带引用的最新上下文
- 从 Mem0、Zep、Letta、Hindsight 迁移记忆数据
- 自托管部署为 agent 团队提供上下文服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is an open-source context system for AI agents: everything you need to give your agents better context.**
> L92: Mirabase is an open-source context system for AI agents, licensed under Apache-2.0: one engine keeps a versioned fi
> L98: - **File system.** Every change creates an immutable version that agents can diff and revert, on main or on a branc

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 22 --> 697
    line [78, 91, 113, 149, 189, 243, 311, 472, 641]
```

2026-12-10 78 → 2026-12-19 641（+563）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9fcf1419df9d` · [字段定义](../../DATASET.md)*
