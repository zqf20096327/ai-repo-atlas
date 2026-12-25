# SweetSophia/noosphere

⭐ 28 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/SweetSophia/noosphere) · [官网](https://noosphere-memory.com) · 个人维护

**给 AI agent 与人类共享的自托管记忆与知识层**

自托管的知识与记忆基础设施：agent 通过 MCP 工具、Hermes MemoryProvider、npm 集成包或 REST API 完成记忆召回、草稿保存与策展；人类通过同一数据的 Markdown wiki 浏览、编辑、审阅与版本恢复。核心机制包括草稿→策展的分级存储、scoped API key 权限隔离、PostgreSQL 全文检索（默认）与可选 pgvector 混合检索、Obsidian 导入导出。依赖 Docker Compose、Node.js 22+，数据持久化于 PostgreSQL 并用 Redis 加速召回。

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

- agent 与人类共享同一记忆数据，支持 OpenClaw/Codex CLI/Hermes/OpenCode/Kilo Code/REST 多入口
- 草稿→策展三级存储、置信度评分与状态生命周期（draft→reviewed→published）
- scoped API key 限制 agent 或用户可读写的内容范围
- 可选 pgvector 混合检索，支持 llama.cpp 本地 embeddings

## 适用场景

- 让编码 agent 跨会话保存与召回项目知识
- 团队把 agent 记忆沉淀为可审阅的 Markdown wiki
- 多 agent 环境下按 scope 隔离知识访问权限

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L4: Noosphere is a self-hosted knowledge and memory layer for AI agents and humans.
> L19: - **Integration-first design**: OpenClaw, Codex CLI, Hermes Agent, OpenCode,
> L152: |OpenClaw|Explicit tools, optional prompt-time auto-recall, memory corpus supplement, CLI helpers|openclaw-noosphe

## 星数曲线

```mermaid
xychart-beta
    title "SweetSophia/noosphere 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-26 28 → 2026-12-25 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2ca84c8e7373` · [字段定义](../../DATASET.md)*
