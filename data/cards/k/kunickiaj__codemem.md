# kunickiaj/codemem

⭐ 88 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 AI 编码代理提供跨会话持久化记忆的伴随工具**

codemem 为 OpenCode、Claude Code、Codex 和 Pi 编码代理提供持久化记忆：捕获决策、死路与仓库陷阱，并在后续提示中自动注入相关上下文。检索采用 FTS5 BM25 词法搜索与 sqlite-vec 语义搜索混合重排；记忆以 SQLite 本地存储，支持 P2P 同步在机器与队友间共享。以 OpenCode 插件、Claude Code 插件与 MCP 服务器形式提供，需 Node.js 24.15+；observer 处理使用用户配置的模型，可能产生费用。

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

- 自动上下文注入，无需手动搜索即可让记忆到达代理
- FTS5 BM25 + sqlite-vec 语义搜索的混合检索与重排
- 本地 SQLite 存储，可选 P2P 同步与队友共享
- 本地 Web 查看器可浏览记忆、会话与 observer 输出

## 适用场景

- 让编码代理在新会话中回忆之前会话做出的技术决策
- 在多台机器间同步某个项目的编码经验记忆
- 与队友共享仓库相关的陷阱与决策知识

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and t
> L13: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked
> L15: - **Claude Code plugin support** — install from the codemem marketplace source

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-22"]
    y-axis "stars" 81 --> 89
    line [82, 83, 84, 85, 86, 87, 88, 88]
```

2026-11-23 82 → 2026-12-22 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e1a2b90d39e8` · [字段定义](../../DATASET.md)*
