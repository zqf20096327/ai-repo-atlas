# kunickiaj/codemem

⭐ 87 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等编码 agent 提供跨会话持久记忆**

codemem 是面向编码 agent 的持久化记忆伴随工具，支持 OpenCode、Claude Code、Codex 与 Pi：自动捕获会话中的决策、弯路与仓库陷阱，用 FTS5 BM25 + sqlite-vec 语义检索混合重排，并在后续提示中自动注入相关上下文。记忆本地存于 SQLite；可选 P2P 同步跨机器共享；观察者处理走用户配置的模型供应商，可能产生调用费用。提供本地 Web 查看器、MCP 端点与 Claude Code 插件市场安装。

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

- 混合检索：FTS5 BM25 词法 + sqlite-vec 语义搜索合并重排
- 自动上下文注入，OpenCode 1/2 双代集成（2 为 beta）
- 多 agent 共享一个项目级记忆库，含 15 个 Pi 原生记忆工具与 MCP 暴露
- 本地 Web 查看器与 OAuth 保护的远程 MCP 自托管

## 适用场景

- 让编码 agent 记住项目决策与踩坑，新会话自动回忆
- 团队成员之间共享项目编码知识
- 多台机器间同步项目记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and t
> L13: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked
> L15: - **Claude Code plugin support** — install from the codemem marketplace source

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23", "2027-01-02"]
    y-axis "stars" 83 --> 89
    line [84, 85, 86, 87, 88, 87, 87]
```

2026-12-04 84 → 2027-01-02 87（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `24b04979d4c3` · [字段定义](../../DATASET.md)*
