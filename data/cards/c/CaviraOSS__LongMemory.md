# CaviraOSS/LongMemory

⭐ 4,664 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**给 LLM 应用与 agent 提供本地持久化、可治理的记忆存储引擎**

TypeScript 实现的认知记忆引擎：基于 SQLite 的本地优先存储，提供不可变内容与溯源、时序真值（记录时间与有效时间分离）、多模式召回（strict/historical/associative/grounded）以及项目、租户、用户、团队等范围的权限治理与生命周期衰减机制。通过 npm 库、CLI、HTTP 服务、MCP server、dashboard 和 VS Code 扩展多种形态提供，为 Claude Desktop、GitHub Copilot、Codex 等约 50 个 agent 宿主与自动化工具提供集成配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 本地优先存储，内存使用无需外部服务
- 5 种召回模式与时序真值、超ceded 事实标记
- 通过 MCP 接入 VS Code、Cursor、Claude Desktop 等数十个宿主
- 提供 npm 库、CLI、HTTP 服务、Docker 与 Python SDK 多种形态

## 适用场景

- 让 Claude Code / Cursor 等 AI 编码工具记住项目决策与历史
- 团队通过共享 server 维护一致的持久记忆
- 为 agent 自动化流水线（n8n/Dify/Flowise）提供记忆能力
- 用 Python 框架（LangGraph/CrewAI/AutoGen）通过 MCP client 接入记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L115: LongMemory connects to your entire AI stack through **Model Context Protocol (MCP)**, the open standard for agent-
> L38: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4597 --> 4670
    line [4603, 4606, 4610, 4613, 4612, 4614, 4616, 4622, 4625, 4626, 4629, 4630, 4631, 4634, 4640, 4645, 4647, 4652, 4654, 4656, 4655, 4656, 4659, 4661, 4664]
```

2026-12-02 4,603 → 2026-12-31 4,664（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1efc6d3943a7` · [字段定义](../../DATASET.md)*
