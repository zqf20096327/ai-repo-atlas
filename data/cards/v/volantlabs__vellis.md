# volantlabs/vellis

⭐ 10 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/volantlabs/vellis) · [官网](https://volantlabs.ai) · 组织维护

**为 AI agent 提供本地优先、带 schema 的上下文图谱记忆系统**

Vellis 是一个面向 AI agent 的上下文图谱引擎：以类型化图（RTG）在本地存储知识，提供显式 schema、变更校验、确定性查询、迁移、快照、回放与审计，通过 MCP 供 Claude、Codex 等 MCP 客户端作为持久共享记忆使用。仓库同时包含可复用组件库 Bibliotek 与首个应用 RTG Knowledge Graph，采用 clone-and-run 分发（未发布包），以 Python 3.14 实现，开发流程由 uv 与 just 管理，设计规格以 Textual SysML v2 模型为规范权威。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 服务器对外提供 schema、CRUD、查询、校验、迁移、快照与回放能力
- 本地优先：图数据存于本机 `.data/` 目录，随 MCP 进程重启自动恢复
- setup 自动检测 Codex/Claude Code/Claude Desktop 并完成用户级 MCP 配置，支持 --json 非交互模式
- 组件库 Bibliotek 与应用 Vellis 独立建模，模型层以 Textual SysML v2 为规范设计

## 适用场景

- 让多个 MCP 客户端（Claude、Codex 等）共享同一份个人上下文记忆
- 作为团队知识底座或自治 agent 的存储层
- 基于 Bibliotek 组件构建后续的图谱类应用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Vellis is an **open-source context graph engine for AI agents** — a typed, local-first
> L25: - **Use Vellis**: run the RTG Knowledge Graph application through MCP (Model Context Protocol)
> L146:  Vellis façade through local MCP transports for human/agent knowledge-system workflows.

## 星数曲线

```mermaid
xychart-beta
    title "volantlabs/vellis 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c71f7f609d84` · [字段定义](../../DATASET.md)*
