# CaviraOSS/LongMemory

⭐ 4,614 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**为 LLM 应用与 Agent 提供本地持久化记忆存储**

TypeScript 实现的认知记忆引擎，为 LLM 应用和自主 Agent 提供持久化记忆层：SQLite 本地存储、时序真值（记录时间与有效时间分离）、不可变内容与溯源、多模式召回（strict/historical/associative/grounded）、生命周期衰减与治理策略。提供库、CLI、HTTP 服务、MCP、dashboard 与 VS Code 扩展等多种形态，通过 MCP 接入 Claude Code、Codex、Gemini CLI、Cursor 等主机，Python SDK 为零依赖 HTTP 客户端，引擎保留在自托管服务端。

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

- SQLite 本地优先存储，内存模式无需外部数据库
- 多模式召回：时序门控、矛盾检测、置信度与权限门控
- 通过 MCP 接入 Claude Code/Codex/Cursor/VS Code 等 Agent 主机
- 嵌入支持 OpenAI 兼容 API、Gemini、AWS Bedrock、Ollama 及本地 HTTP 模型

## 适用场景

- 让编码 Agent 跨会话记住项目决策、架构与故障历史
- 团队共享持久化项目记忆空间
- 为自动化工作流（n8n/Dify/Flowise）添加可治理的记忆工具

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L22: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code
> L169: - **Operational surfaces** through HTTP, MCP, dashboard, VS Code, n8n, and framework-native MCP clients.

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 4536 --> 4621
    line [4543, 4571, 4572, 4574, 4575, 4577, 4578, 4580, 4583, 4585, 4584, 4585, 4587, 4589, 4591, 4597, 4601, 4603, 4606, 4610, 4613, 4612, 4614]
```

2026-11-07 4,543 → 2026-12-07 4,614（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3b44a7f7d40a` · [字段定义](../../DATASET.md)*
