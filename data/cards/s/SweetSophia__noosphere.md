# SweetSophia/noosphere

⭐ 28 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/SweetSophia/noosphere) · [官网](https://noosphere-memory.com) · 个人维护

**为 AI agent 与人共用的自托管记忆/知识层**

自托管的知识与记忆层，agent 用于召回、保存和整理项目级持久知识，人通过同一份数据获得可浏览的 Markdown wiki（主题、修订历史、范围访问、Obsidian 导入导出）。数据层基于 PostgreSQL（默认全文检索，可选 pgvector 混合检索）加 Redis。提供五类集成面：OpenClaw、Codex CLI/MCP、Hermes Agent、OpenCode、Kilo Code 及任意 REST 客户端；agent 保存默认为草稿记忆候选，经人工策展后进入 wiki 文章。安装依赖 Docker Compose v2 与 Node.js 22+，通过打包启动器或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 与人共享同一记忆数据，支持多 agent 系统同时接入
- 草稿保存→策展工作流：自动记忆可审查后晋升为 wiki 文章
- 作用域 API key 限制 agent/用户可读写的内容
- 可选 pgvector 混合检索，支持 llama.cpp 本地 embeddings

## 适用场景

- 让编码 agent 跨会话召回项目上下文与已确认事实
- 把 agent 自动捕获的记忆策展成团队可维护的 wiki
- 多 agent 工具（Codex CLI、OpenCode 等）共用一个知识实例
- 通过 Obsidian 工作流同步 Markdown 知识库

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4: Noosphere is a self-hosted knowledge and memory layer for AI agents and humans.
> L19: - **Integration-first design**: OpenClaw, Codex CLI, Hermes Agent, OpenCode,
> L186: The memory layer normalizes results from providers, ranks them, deduplicates

## 星数曲线

```mermaid
xychart-beta
    title "SweetSophia/noosphere 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-22 28 → 2026-12-21 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f72d2ff06946` · [字段定义](../../DATASET.md)*
