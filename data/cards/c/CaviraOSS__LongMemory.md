# CaviraOSS/LongMemory

⭐ 4,622 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**为 LLM 应用与 Agent 提供本地持久化记忆的引擎**

面向 LLM 应用与自主代理的认知记忆引擎，以本地 SQLite 存储（内存模式无需外部服务）提供持久记忆，支持时间真值分离、不可变内容与溯源、五种召回模式（严格/历史/联想/接地/多语言）、治理化的项目记忆与生命周期衰减。通过 npm 库、CLI、自托管 HTTP 服务、MCP、dashboard、VS Code 扩展多形态运行，并对接 Claude Code、Codex、Gemini CLI、Cursor、n8n、Dify、LangGraph 等 AI 工具栈。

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

- 本地 SQLite 持久化，内存模式无需外部数据库
- 时间真值（记录时间/有效时间分离）与不可变记忆、溯源链
- 五种召回模式：strict/historical/associative/grounded/multilingual
- 通过 MCP 接入 Claude Code、Codex、Cursor、n8n、Dify、LangGraph 等工具栈

## 适用场景

- 让 Claude Code/Copilot 等编程助手跨会话记住项目决策与架构
- 为团队提供共享的项目记忆空间与审计溯源
- 在 n8n/Dify/Flowise 自动化流程中注入可治理的上下文
- Python 框架（LangGraph/CrewAI/AutoGen）中接入长期记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L22: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code
> L168: - **Embeddings** through OpenAI-compatible APIs, Gemini, AWS Bedrock, Ollama, Siray, and local HTTP models.

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4571 --> 4626
    line [4575, 4577, 4578, 4580, 4583, 4585, 4584, 4585, 4587, 4589, 4591, 4597, 4601, 4603, 4606, 4610, 4613, 4612, 4614, 4616, 4622, 4622]
```

2026-11-12 4,575 → 2026-12-11 4,622（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2a8ec15f1724` · [字段定义](../../DATASET.md)*
