# ComposioHQ/composio

⭐ 31,494 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/ComposioHQ/composio) · [官网](https://docs.composio.dev) · 组织维护

**为 AI Agent 提供 1000+ 工具接入、认证与沙箱的 SDK 平台**

Composio 是一个 AI Agent 工具集成平台的 SDK monorepo，包含 TypeScript SDK（@composio/core）、Python SDK（composio）、CLI 及多框架 provider 适配器。它为 agent 提供 1000+ 预认证工具集、按用户的会话管理、认证、触发器和沙箱执行环境；默认会话通过 meta tools 在运行时动态发现、认证并执行工具，避免将全部工具定义载入上下文。每个会话还可暴露托管 MCP 端点供 MCP 客户端连接。需要 COMPOSIO_API_KEY 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,113 位贡献者
- 涨星:近 1 天 **+29**(自 20261016 起算)
- 安装:npm 包 `@composio/core` 月下载 4,557,062
- 平台:— · 协议:MCP

## 能力要点

- 1000+ 预认证工具集与按用户会话管理
- meta tools 运行时动态发现与执行工具，减少上下文占用
- 每个会话可暴露托管 MCP 端点
- 提供 OpenAI、Anthropic、LangChain、CrewAI 等 15+ 框架适配器

## 适用场景

- 给 agent 接入第三方应用工具而无需自行处理认证
- 通过 MCP 端点让 Cursor/Claude 等客户端使用工具
- 在 shell 中搜索、执行工具并编写工作流脚本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: Composio gives your AI agents 1000+ pre-authenticated toolkits, per-user sessions, authentication, triggers, and a 
> L27: - **Provider adapters** for OpenAI Agents, Claude Agent SDK, Vercel AI SDK, LangChain, and more
> L79: A provider adapts Composio tools to your agent framework's native tool format:

## 星数曲线

```mermaid
xychart-beta
    title "ComposioHQ/composio 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 30933 --> 31517
    line [30981, 31017, 31036, 31048, 31061, 31071, 31086, 31113, 31147, 31164, 31185, 31208, 31219, 31236, 31271, 31293, 31316, 31331, 31349, 31365, 31388, 31398, 31415, 31437, 31445, 31469, 31469]
```

2026-11-08 30,981 → 2026-12-08 31,469（+488）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `15382fa90828` · [字段定义](../../DATASET.md)*
