# yantrikos/yantrikdb-mcp

⭐ 24 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yantrikos/yantrikdb-mcp) · [官网](https://yantrikdb.com) · 个人维护

**为 AI agent 提供跨会话持久认知记忆的 MCP 服务器**

基于 YantrikDB Rust 引擎的 MCP 服务器，为 MCP 兼容客户端提供跨会话的持久结构化记忆，包含语义召回、知识图谱、时间衰减、矛盾检测与自主整理机制，提供 21 个 MCP 工具。支持嵌入式引擎、网络数据库与 MCP 服务器三种形态，默认本地 SQLite 存储，数据不出本机、无遥测。以 PyPI 包分发，提供 pip 快速安装、Claude Code 插件与 Cursor 仓库导入等 stdio 单客户端安装方式，并可向多个客户端注册共享服务器。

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

- 21 个 MCP 工具：remember/recall/think/graph/conflict 等
- 矛盾检测与知识图谱：think() 标记冲突并在下次召回时返回 open_conflicts
- 共享本地服务器模式：多会话/多客户端即时共享记忆
- 便携 Agent Skills 技能 persistent-memory，附带多语言嵌入模型选项

## 适用场景

- 让 Claude Code/Cursor 等 agent 跨会话记住项目上下文
- 检测 agent 存储的记忆之间的矛盾并提示冲突
- 团队通过 HTTP 集群共享一个记忆数据库

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: **YantrikDB — Cognitive memory for AI agents. Persistent semantic recall, knowledge graph, contradiction detection, 
> L23: |**What it is**|An MCP server that gives any MCP-compatible AI agent persistent, structured, queryable memory acros
> L28: |**Tools**|21 — remember, recall, forget, correct, think, memory, graph, conflict, trigger, session, temporal, proc

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-mcp 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-13", "2026-12-19"]
    y-axis "stars" 23 --> 26
    line [25, 24, 24]
```

2026-11-20 25 → 2026-12-19 24（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9d96ad02b572` · [字段定义](../../DATASET.md)*
