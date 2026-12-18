# kunickiaj/codemem

⭐ 88 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等 coding agent 提供跨会话持久记忆的插件**

codemem 为 OpenCode、Claude Code、Codex 与 Pi coding agent 提供跨会话、跨机器的持久编码记忆：自动捕获决策、死胡同与仓库陷阱，并在后续提示中自动注入相关上下文。检索采用 FTS5 BM25 词法搜索与 sqlite-vec 语义搜索合并重排；记忆存储在本机 SQLite，支持 P2P 同步与团队共享，提供本地 Web 查看器与 OAuth 保护的远程 MCP 接入。observer 处理使用用户配置的模型，可能产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动捕获会话活动并自动注入相关记忆，无需手动检索
- FTS5 BM25 词法检索 + sqlite-vec 语义检索合并重排
- OpenCode/Claude Code/Codex/Pi 共享同一项目级存储
- 本地 Web 查看器与 OAuth 保护的远程 MCP 端点

## 适用场景

- 让 coding agent 在新会话中记得此前的实现决策与踩坑记录
- 在多台机器间通过 P2P 同步项目记忆
- 团队成员之间共享项目知识

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and 
> L22: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked
> L26: - **Pi coding agent** — session capture, automatic recall, and 15 native memory tools including `memory_session_sea

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 81 --> 89
    line [82, 83, 84, 85, 86, 87, 88]
```

2026-11-19 82 → 2026-12-18 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1492b1121e7a` · [字段定义](../../DATASET.md)*
