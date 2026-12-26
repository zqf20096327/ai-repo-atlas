# yantrikos/yantrikdb-mcp

⭐ 24 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yantrikos/yantrikdb-mcp) · [官网](https://yantrikdb.com) · 个人维护

**给 AI agent 提供跨会话持久记忆的 MCP 服务器**

基于 YantrikDB Rust 引擎的 MCP 服务器，为 MCP 兼容客户端提供跨会话的持久化结构化记忆，包含语义召回、知识图谱、矛盾检测、时间衰减与自主整理机制，共 21 个工具。数据默认存于本地 SQLite，全部留在本机、无遥测。提供共享本地服务器、单客户端 stdio、远程集群三种运行模式，安装时可用 connect 命令自动写入 Claude Code、Cursor、Codex 等客户端配置并注入全局指令块。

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
- 矛盾检测：recall 返回 open_conflicts 标记
- connect 命令自动注册多客户端配置并注入指令块
- 本地 SQLite 存储，无遥测、无外部服务

## 适用场景

- 让 Claude Code / Cursor 在多个会话间共享持久记忆
- 团队通过 HTTP 集群共享一份 agent 记忆库
- 给 agent 加装知识图谱与矛盾检测的记忆层

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L23: |**What it is**|An MCP server that gives any MCP-compatible AI agent persistent, structured, queryable memory acros
> L28: |**Tools**|21 — remember, recall, forget, correct, think, memory, graph, conflict, trigger, session, temporal, proc
> L5: Works with Claude Code, Cursor, Windsurf, Hermes Agent, Prime Agent, and any MCP-compatible client. Ships a portable

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-mcp 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-26"]
    y-axis "stars" 23 --> 26
    line [25, 24, 24]
```

2026-11-27 25 → 2026-12-26 24（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bdec1e3bd88c` · [字段定义](../../DATASET.md)*
