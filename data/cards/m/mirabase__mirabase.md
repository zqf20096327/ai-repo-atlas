# mirabase/mirabase

⭐ 1,709 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/mirabase/mirabase) · [官网](https://mirabase.io) · 组织维护 · 中文 README

**给 AI agent 提供共享文件、知识与长期记忆的上下文系统**

开源的 AI agent 上下文系统，Apache-2.0 许可。核心是 Context Compiler：将版本化文件系统、可检索知识库与长期记忆编译为每个任务一份带引用、有 token 预算的 context pack。文件每次修改生成不可变版本，可 diff 与回滚；记忆条目引用来源版本与句子并随文件变更后台更新（需接入语言模型）。多个 agent（MCP 客户端、REST API、TS/Python/Go SDK）共享同一 Space，各带独立权限。可自托管（Docker）或使用运行同引擎的官方云服务。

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

- Context Compiler 按任务输出带引用、带 token 预算的 context pack
- 版本化文件系统：每次变更不可变，支持 diff、回滚与 If-Match 乐观写
- 长期记忆引用来源版本与句子，文件变更后自动更新
- 提供 MCP 服务器、REST API 与 TypeScript/Python/Go SDK 及多框架集成包

## 适用场景

- 让 Claude Code、Codex、Cursor 跨会话共享项目文件与记忆
- 为自建 agent 或聊天产品提供统一的文件、搜索与记忆 API
- 在文件改动后让新 agent 基于最新事实并引用来源作答
- 用版本回滚与写前校验防止 agent 覆盖他人改动

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mirabase is an open-source context system for AI agents: everything you need to give your agents better context.**
> L98: Mirabase is an open-source context system for AI agents, licensed under Apache-2.0: one engine keeps a versioned fi
> L107: - **Context Compiler.** One call returns the cited passages and memories a task needs within its token budget: on 

## 星数曲线

```mermaid
xychart-beta
    title "mirabase/mirabase 星数(近 17 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 1872
    line [78, 91, 113, 149, 189, 243, 311, 472, 641, 914, 1036, 1092, 1218, 1290, 1433, 1626, 1709]
```

2026-12-10 78 → 2026-12-27 1,709（+1,631）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1e2c5cf71af2` · [字段定义](../../DATASET.md)*
