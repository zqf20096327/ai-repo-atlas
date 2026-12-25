# CaviraOSS/LongMemory

⭐ 4,656 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**为 LLM 应用与 agent 提供本地持久化长期记忆的引擎**

以 TypeScript 实现的认知记忆引擎，为 LLM 应用和自主 agent 提供持久化存储：基于 SQLite 的本地优先存储，支持不可变内容、溯源和时间性真值（记录时间与有效时间分离），提供严格、历史、联想、多语言等召回模式及生命周期管理（衰减、强化、合并）。可通过 npm 库、CLI、自托管 HTTP 服务、MCP、dashboard 与 VS Code 扩展使用，并为 Claude Code、Codex、Cursor、Cline、n8n、Dify 等提供集成配置。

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

- SQLite 本地存储，内存模式下无需外部数据库或服务
- 时间性真值与不可变记忆：记录时间/有效时间分离、内容与溯源不可改写
- 5 种召回模式含矛盾、置信度、权限与 token 成本门控
- 通过 MCP 接入 Claude Code、Cursor、Windsurf、Cline、Dify、n8n 等

## 适用场景

- 让编码助手（Claude Code/Cursor/Copilot）跨会话记住项目决策与历史
- 为 agent 框架（LangGraph/CrewAI/AutoGen）添加治理型长期记忆
- 团队共享记忆空间，替代在 Slack/Notion 中翻找历史决策
- 对记忆做审计与溯源，追踪决策链与被取代的事实

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L38: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code
> L190: LongMemory connects to your entire AI stack through **Model Context Protocol (MCP)**, the open standard for agent-

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4581 --> 4662
    line [4587, 4589, 4591, 4597, 4601, 4603, 4606, 4610, 4613, 4612, 4614, 4616, 4622, 4625, 4626, 4629, 4630, 4631, 4634, 4640, 4645, 4647, 4652, 4654, 4656, 4656]
```

2026-11-26 4,587 → 2026-12-25 4,656（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7e8a1f8360e6` · [字段定义](../../DATASET.md)*
