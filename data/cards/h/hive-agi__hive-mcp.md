# hive-agi/hive-mcp

⭐ 31 · Clojure · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/hive-agi/hive-mcp) · [官网](https://hive-mcp.com) · 组织维护

**给 Claude Code 等 MCP 客户端提供持久项目记忆与多智能体协作的服务器**

用 Clojure 编写的 MCP 服务器（AGPL-3.0），为 AI 编码会话提供项目级持久记忆：记忆条目带语义搜索与 TTL 衰减，知识图谱存储结构化边，session 仪式（catchup/wrap）在会话间重建与固化上下文，另提供 agent spawn 与 hivemind 协调等工具供子智能体（lings）运行。架构为 addon host，核心扩展点均有 noop 默认实现，通过 bb-mcp 客户端入口注册到 Claude Code/Codex。依赖 Java 21、Babashka、Clojure CLI，语义搜索可选 Ollama。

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

- 持久项目记忆：语义搜索、TTL 衰减、项目作用域（HCR）
- 知识图谱工具存储知识间结构化边
- catchup/wrap 两个会话仪式跨会话延续上下文
- 多智能体协调：agent spawn、hivemind shout/ask、文件声明

## 适用场景

- 跨会话延续代码库的约定、决策与片段记忆
- 多个子智能体协作开发时的协调与知识共享
- 以知识图谱组织项目知识并可语义检索

## 场景标签

`Agent 记忆` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L1: # hive-mcp
> L227: hive-mcp is a **host**: a runtime that other things mount into. It is not a library you
> L253: Tools are grouped into **domain roots**, each a namespace with subcommands (`memory add`,

## 星数曲线

```mermaid
xychart-beta
    title "hive-agi/hive-mcp 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-20 30 → 2026-12-19 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0247537d5e7c` · [字段定义](../../DATASET.md)*
