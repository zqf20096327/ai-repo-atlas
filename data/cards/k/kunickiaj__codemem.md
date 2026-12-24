# kunickiaj/codemem

⭐ 87 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等 AI 编码代理提供跨会话持久记忆**

codemem 是面向 OpenCode、Claude Code、Codex 与 Pi 编码代理的持久化记忆工具：自动捕获会话中的决策、失败尝试与仓库陷阱，存入本机 SQLite，通过 FTS5 BM25 词汇检索与 sqlite-vec 语义检索混合重排，在后续提示中自动注入相关上下文。提供 OpenCode 插件与 Claude Code 插件安装、多代理共享一个项目级记忆库、P2P 同步与队友共享、本地 Web 查看器及 OAuth 保护的远程 MCP 访问。观察者处理使用用户配置的模型提供方，可能产生费用或消耗额度。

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

- 自动上下文注入：相关记忆无需手动搜索即到达代理
- FTS5 BM25 + sqlite-vec 语义检索混合重排
- OpenCode、Claude Code、Codex、Pi 共享一个项目级存储
- 本地 Web 查看器与 OAuth 保护的远程 MCP 端点

## 适用场景

- 让编码代理在新会话中记住此前的决策与原因
- 在多台机器或队友之间同步项目编码知识
- 检索历史会话中踩过的坑与失败尝试

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and t
> L13: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked
> L16: - **Multi-agent** — OpenCode, Claude Code, Codex, and pi share one project-scoped store

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 81 --> 89
    line [82, 83, 84, 85, 86, 87, 88, 87, 87]
```

2026-11-25 82 → 2026-12-24 87（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6affeabc4db4` · [字段定义](../../DATASET.md)*
