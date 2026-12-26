# mirabase/mirabase

⭐ 1,626 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护 · 中文 README

**为 AI agent 提供共享记忆与上下文的开源系统**

开源的 agent 上下文系统：Context Compiler 将带版本的文件系统、可搜索知识库与长期记忆编译为每次任务一个带引用、受 token 预算约束的上下文包。文件每次修改生成不可变版本，连接语言模型后后台抽取并随文件更新记忆，每条记忆引用其源版本与句子。Claude Code、Codex、Cursor 等 MCP 客户端与 LangChain/LlamaIndex 等框架通过 REST API、SDK（TS/Python/Go）、CLI 或 MCP 接入同一 Space。Apache-2.0 许可，支持 Docker 自托管或使用 Mirabase Cloud 托管服务。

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
- 版本化文件系统支持 diff 与回滚，记忆随文件变更在后台更新并溯源到版本与句子
- 多个 MCP 客户端与多语言 SDK 共享同一 Space
- 提供 @mirabase/migrate 从 Mem0、Zep、Letta 等系统迁移数据

## 适用场景

- 让团队中多个编码 agent 共享同一份记忆与项目事实
- 替换全上下文投放，按 token 预算生成带引用的任务上下文
- 将 Obsidian 库等已有资料导入为版本化文件供 agent 检索
- 从 Mem0/Zep/Letta 等记忆系统迁移数据

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is an open-source context system for AI agents: everything you need to give your agents better context.**
> L92: Mirabase is an open-source context system for AI agents, licensed under Apache-2.0: one engine keeps a versioned fi
> L113: |Claude Code, Codex, Cursor, Windsurf, VS Code, Claude Desktop, DeepSeek Harness|Gives each connected agent MCP to

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 1780
    line [78, 91, 113, 149, 189, 243, 311, 472, 641, 914, 1036, 1092, 1218, 1290, 1433, 1626]
```

2026-12-10 78 → 2026-12-26 1,626（+1,548）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c6899826d902` · [字段定义](../../DATASET.md)*
