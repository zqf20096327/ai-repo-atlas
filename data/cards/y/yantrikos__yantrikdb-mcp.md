# yantrikos/yantrikdb-mcp

⭐ 24 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yantrikos/yantrikdb-mcp) · [官网](https://yantrikdb.com) · 个人维护

**给 AI agent 提供跨会话持久认知记忆的 MCP 服务器**

基于 YantrikDB Rust 引擎的 MCP 服务器，为兼容 MCP 的客户端提供持久化、结构化、可查询的记忆：语义召回、知识图谱、矛盾检测与自动整合，提供 21 个工具（remember/recall/think/graph 等）。默认本地 SQLite 存储，全部数据留在本机、无遥测；亦支持 HTTP 集群模式用于团队/多机。提供三种部署形态：登录自启的本地共享服务器、Claude Code 插件/Cursor 导入的 stdio 单客户端、远程 HTTP 服务器，并用 connect 命令自动写入各客户端配置与全局指令。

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

- 21 个 MCP 工具：记忆存取、时间衰减、矛盾检测、知识图谱、过程学习
- connect 命令自动向 Claude/Codex/Cursor 等客户端注册服务器并写入指令块
- 三种部署形态：本地共享服务器、stdio 单客户端插件、HTTP 集群
- 本地 SQLite 存储，无遥测、无外部服务

## 适用场景

- 让 Claude Code/Cursor 等 agent 在多个会话间共享并持久保存记忆
- 团队通过 HTTP 集群集中管理 agent 记忆
- 检测 agent 存储信念之间的矛盾并标记冲突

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
    x-axis ["2026-11-24", "2026-12-13", "2026-12-23"]
    y-axis "stars" 23 --> 26
    line [25, 24, 24]
```

2026-11-24 25 → 2026-12-23 24（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5379ed7fe10f` · [字段定义](../../DATASET.md)*
