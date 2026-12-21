# CaviraOSS/LongMemory

⭐ 4,647 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**为 LLM 应用与 AI Agent 提供本地持久化记忆的存储引擎**

面向 LLM 应用与自主 Agent 的认知记忆引擎，基于 SQLite 提供本地持久化存储，记录内容、来源与时间真值，支持严格/历史/联想/多语言等召回模式与 token 预算约束的证据选择。以 TypeScript 引擎形态提供，覆盖 npm 库、CLI、HTTP 服务、MCP、Dashboard 与 VS Code 扩展；通过 MCP 接入 Claude Code、Codex、Cursor、Copilot 等宿主，提供项目记忆、团队共享空间、生命周期衰减与治理策略。嵌入式使用无需外部数据库或服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 本地持久化存储，记录不可变内容、来源与时间真值
- 多种召回模式：严格、历史、联想、接地与多语言召回
- 通过 MCP 接入 Claude Code、Codex、Cursor、Copilot、n8n、Dify 等
- 提供 npm 库、CLI、HTTP 服务、Docker、Dashboard 与 VS Code 扩展

## 适用场景

- 让 AI 编程助手跨会话记住项目决策、架构与历史问题
- 团队共享项目记忆与决策审计追踪
- 为 Agent 工作流添加受治理的长期记忆
- 记忆需要时间真值与来源溯源的应用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L22: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code
> L174: LongMemory connects to your entire AI stack through **Model Context Protocol (MCP)**, the open standard for agent-

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4578 --> 4653
    line [4585, 4584, 4585, 4587, 4589, 4591, 4597, 4601, 4603, 4606, 4610, 4613, 4612, 4614, 4616, 4622, 4625, 4626, 4629, 4630, 4631, 4634, 4640, 4645, 4647]
```

2026-11-22 4,585 → 2026-12-21 4,647（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fe712cd49350` · [字段定义](../../DATASET.md)*
