# kunickiaj/codemem

⭐ 88 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**给 OpenCode/Claude Code 等 AI 编码 agent 提供跨会话持久记忆**

codemem 是面向编码 agent（OpenCode、Claude Code、Codex、Pi）的持久化记忆工具：捕获会话中的决策与仓库陷阱，存入本机 SQLite，通过 FTS5 BM25 词汇检索与 sqlite-vec 语义检索合并重排，并在后续提示中自动注入相关上下文。支持 P2P 跨机同步与团队共享、本地 Web 查看器、自托管 OAuth 保护的远程 MCP 端点。需 Node.js 24.15+；观察者处理使用用户配置的模型，可能产生费用；Intel Mac 仅保留词汇检索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动上下文注入，无需手动检索
- FTS5 BM25 + sqlite-vec 语义检索合并重排
- OpenCode、Claude Code、Codex、Pi 共享一个项目级存储
- 本地 SQLite 存储与内置 Web 查看器

## 适用场景

- 让编码 agent 记住项目决策，新会话直接召回
- 团队间共享项目经验与陷阱知识
- 在多台机器间同步项目记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and 
> L22: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked
> L25: - **Multi-agent** — OpenCode, Claude Code, Codex, and pi share one project-scoped store

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 81 --> 89
    line [82, 83, 84, 85, 86, 87, 88, 88]
```

2026-11-20 82 → 2026-12-19 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `557ff19a76d2` · [字段定义](../../DATASET.md)*
