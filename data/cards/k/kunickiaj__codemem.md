# kunickiaj/codemem

⭐ 88 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kunickiaj/codemem) · [官网](https://codemem.sh) · 个人维护

**为 OpenCode/Claude Code 等 AI 编码代理提供跨会话持久记忆**

codemem 为 OpenCode、Claude Code、Codex 与 Pi 编码代理提供跨会话、跨机器的持久化记忆：捕获决策、死路与仓库特有的坑，并通过混合检索（FTS5 BM25 词法 + sqlite-vec 语义）在后续提示中自动注入相关上下文。存储为本机 SQLite，支持 P2P 同步与团队共享；提供本地 Web 查看器与 MCP 远程接入。需 Node.js 24.15+；观察者处理使用用户配置的模型提供方，可能产生费用或消耗额度。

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

- 混合检索：FTS5 BM25 词法 + sqlite-vec 语义搜索合并重排序
- 自动上下文注入，OpenCode 1/2 双代插件支持
- 多代理共享同一项目级存储（OpenCode/Claude Code/Codex/Pi）
- 本地 SQLite 存储与可选 P2P 同步、团队共享

## 适用场景

- 让编码代理在新会话中自动回忆此前的架构决策
- 在多台机器间同步项目的编码记忆
- 与队友共享仓库中的踩坑与修复经验

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: codemem is persistent coding memory across sessions, machines, and teammates for OpenCode, Claude Code, Codex, and 
> L22: - **Hybrid retrieval** — FTS5 BM25 lexical search + sqlite-vec semantic search, merged and re-ranked
> L24: - **Claude Code plugin support** — install from the codemem marketplace source

## 星数曲线

```mermaid
xychart-beta
    title "kunickiaj/codemem 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-20"]
    y-axis "stars" 81 --> 89
    line [82, 83, 84, 85, 86, 87, 88, 88]
```

2026-11-21 82 → 2026-12-20 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `eadbd2b5d553` · [字段定义](../../DATASET.md)*
