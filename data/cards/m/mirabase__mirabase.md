# mirabase/mirabase

⭐ 1,433 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护

**为 AI agent 供给带引用、控 token 的上下文包的开源上下文系统**

开源的 agent 上下文系统，采用 Apache-2.0 许可：一个引擎在同一份数据上维护版本化文件系统、知识库与长期记忆，Context Compiler 按任务在 token 预算内返回带引用的上下文包。文件变更后后台更新记忆，每条记忆引用其来源版本与句子，可通过 Web 控制台图上追溯。Claude Code、Codex、Cursor 等 MCP 客户端共享同一 Space；应用经 REST API 或 TypeScript/Python/Go SDK 访问，各持独立权限。可 Docker 自托管或使用同引擎的 Mirabase Cloud 托管服务。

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

- Context Compiler 按任务输出带引用、token 预算内的上下文包
- 版本化文件系统：每次变更生成不可变版本，可 diff 与回滚
- 长期记忆引用来源版本与句子，文件变更后自动更新
- 提供 MCP server、CLI 及 LangChain/LlamaIndex 等多框架集成包

## 适用场景

- 让多个编码 agent 跨会话共享文件、知识与记忆上下文
- 为每个任务在 token 预算内检索带出处的上下文
- 从 Mem0/Zep/Letta 等记忆系统一键迁移数据

## 场景标签

`Agent 记忆` `RAG` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is an open-source context system for AI agents: everything you need to give your agents better context.**
> L94: Mirabase is an open-source context system for AI agents, licensed under Apache-2.0: one engine keeps a versioned fi
> L103: - **Context Compiler.** One call returns the cited passages and memories a task needs within its token budget: on 

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 1568
    line [78, 91, 113, 149, 189, 243, 311, 472, 641, 914, 1036, 1092, 1218, 1290, 1433]
```

2026-12-10 78 → 2026-12-25 1,433（+1,355）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b97b8d0389f4` · [字段定义](../../DATASET.md)*
