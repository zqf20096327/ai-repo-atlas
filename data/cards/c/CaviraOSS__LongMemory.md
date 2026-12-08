# CaviraOSS/LongMemory

⭐ 4,616 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**为 LLM 应用与 agent 提供本地持久化、可治理的长期记忆存储**

LongMemory 是面向 LLM 应用与自主 agent 的认知记忆引擎，基于 SQLite 提供本地持久化存储，支持时间真值、不可变内容与溯源、五种召回模式（严格/历史/联想/落地/多语言）以及按项目/租户/用户/角色的权限治理。以 TypeScript 引擎交付，覆盖 npm 库、CLI、HTTP 服务、MCP、仪表盘和 VS Code 扩展；内存模式无需外部服务，落地证据回答适配器最多一次模型调用。README 未给出许可与部署硬件要求细节。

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

- SQLite 本地持久化，含时间真值与不可变溯源
- strict/historical/associative/grounded/multilingual 五种召回模式
- 通过 MCP 接入 Claude Code、Codex、Cursor、n8n 等多类宿主
- npm/CLI/HTTP/MCP/仪表盘/VS Code 同一 TypeScript 引擎

## 适用场景

- 让 Claude Code、Cursor 等 AI 编码工具跨会话记住项目决策与历史
- 团队共享项目记忆，避免每个人重复解释上下文
- 在 n8n/Dify/Flowise 工作流中加入带治理的记忆能力
- 为 Python 框架（LangGraph/CrewAI/AutoGen）的 agent 接入持久记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L22: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code
> L174: LongMemory connects to your entire AI stack through **Model Context Protocol (MCP)**, the open standard for agent-

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4567 --> 4618
    line [4571, 4572, 4574, 4575, 4577, 4578, 4580, 4583, 4585, 4584, 4585, 4587, 4589, 4591, 4597, 4601, 4603, 4606, 4610, 4613, 4612, 4614, 4614]
```

2026-11-08 4,571 → 2026-12-08 4,614（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b322134122b8` · [字段定义](../../DATASET.md)*
