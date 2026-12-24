# hive-agi/hive-mcp

⭐ 31 · Clojure · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/hive-agi/hive-mcp) · [官网](https://hive-mcp.com) · 组织维护

**面向 AI 编程工作流的 MCP 记忆与多 agent 协调服务器**

为 Claude Code、Codex 等 MCP 客户端提供持久化、项目作用域的记忆与知识图谱：以语义检索保存约定、决策与代码片段，通过 catch-up / wrap-up 两个会话仪式实现跨会话上下文重建与沉淀；同时作为 addon host / agent harness 支持多 agent 协调（lings、hivemind、kanban 工具）。架构为闭核加 IAddon 扩展，Clojure 编写，FOSS 启动包包含 Chroma、知识图谱存储、Emacs/tmux vessel 等插件；需 Babashka、Java 21、Clojure CLI 等宿主依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化项目作用域记忆，带语义搜索与 TTL 衰减
- 知识图谱存储结构化边关系，可 traverse 子图
- catch-up / wrap-up 会话仪式与 multi 一键批处理
- 多 agent 协调：agent spawn、hivemind 广播、文件声明与 kanban

## 适用场景

- 跨会话延续对同一代码库的架构与约定认知，无需重复解释
- 多 agent 并行开发时通过 hivemind 与 kanban 协调任务
- 将项目操作知识以 Agent Skills 形式分发到多个 MCP 客户端

## 场景标签

`多智能体` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: MCP
> L227: hive-mcp is a **host**: a runtime that other things mount into. It is not a library you
> L239: In one sentence: **hive-mcp is an addon host that doubles as an agent harness.** Your MCP

## 星数曲线

```mermaid
xychart-beta
    title "hive-agi/hive-mcp 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-25 31 → 2026-12-24 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `3784a129a337` · [字段定义](../../DATASET.md)*
