# yantrikos/yantrikdb-mcp

⭐ 25 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yantrikos/yantrikdb-mcp) · [官网](https://yantrikdb.com) · 个人维护

**给 MCP 兼容 AI 代理提供跨会话持久认知记忆的服务器**

以 MCP 服务器形式交付的代理持久记忆层：支持语义回忆、知识图谱、矛盾检测与时间衰减，底层为 YantrikDB Rust 引擎。提供 21 个 MCP 工具（remember/recall/think/graph 等），嵌入引擎默认使用 potion 系列嵌入模型，可选 ONNX MiniLM 与多语言嵌入。支持三种运行方式：本地共享服务、单客户端 stdio、远程 HTTP 集群。pip 安装，`connect` 命令自动注册到各客户端并备份配置；数据存本地 SQLite，无遥测。MIT 许可（引擎 Apache-2.0）。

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

- 21 个 MCP 工具覆盖记忆读写、知识图谱与矛盾检测
- 本地共享服务模式：所有会话即时共享同一记忆
- connect 命令自动写入 Claude/Codex/Cursor 等客户端配置并原子备份
- 数据全部本地存储，无遥测与外部服务

## 适用场景

- 让 Claude Code/Cursor 等编码代理跨会话记住项目上下文
- 团队通过 HTTP 集群共享代理记忆库
- 检测代理存储信念之间的矛盾并标记冲突

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L24: |**What it is**|An MCP server that gives any MCP-compatible AI agent persistent, structured, queryable memory acros
> L29: |**Tools**|21 — remember, recall, forget, correct, think, memory, graph, conflict, trigger, session, temporal, proc
> L5: Works with Claude Code, Cursor, Windsurf, Hermes Agent, Prime Agent, and any MCP-compatible client. Ships a portable

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-mcp 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-30", "2027-01-02"]
    y-axis "stars" 23 --> 26
    line [25, 24, 25, 25]
```

2026-12-04 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `23dcb80f8eb0` · [字段定义](../../DATASET.md)*
