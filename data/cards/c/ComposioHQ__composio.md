# ComposioHQ/composio

⭐ 31,388 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ComposioHQ/composio) · [官网](https://docs.composio.dev) · 组织维护

**为 AI agent 提供 1000+ 工具集接入的 SDK**

Composio 是一个 SDK monorepo，包含 TypeScript SDK、Python SDK 与 CLI，为 AI agent 提供 1000+ 预认证工具集、按用户会话、认证、触发器与沙箱。默认会话提供可在运行时发现、认证并执行应用工具的元工具，避免向上下文加载数百个工具定义；每个会话还可暴露托管 MCP 端点供 MCP 客户端接入。需要从 dashboard 获取 COMPOSIO_API_KEY。提供面向 OpenAI、Anthropic、LangChain 等 agent 框架的 provider 适配器，TypeScript SDK 要求 Node 22+，Python SDK 支持 Python 3.11+。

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

- 1000+ 预认证工具集与按用户会话、认证、触发器、沙箱
- 会话元工具在运行时发现/认证/执行工具，减少上下文中的工具定义
- 每个会话可暴露托管 MCP 端点，供 Claude、Cursor 等 MCP 客户端接入
- CLI 提供 search/execute/link/run 子命令，为编码 agent 提供本地工具面

## 适用场景

- 为自建 agent 接入跨 1000+ 应用的工具调用
- 通过 MCP 端点让 Claude/Cursor 等 MCP 客户端使用工具
- 在 shell 中搜索并执行工具、脚本化工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: Composio gives your AI agents 1000+ pre-authenticated toolkits, per-user sessions, authentication, triggers, and a 
> L22: This is the Composio SDK monorepo. It contains:
> L79: A provider adapts Composio tools to your agent framework's native tool format:

## 星数曲线

```mermaid
xychart-beta
    title "ComposioHQ/composio 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 30657 --> 31454
    line [30811, 30832, 30844, 30864, 30723, 30981, 31017, 31036, 31048, 31061, 31071, 31086, 31113, 31147, 31164, 31185, 31208, 31219, 31236, 31271, 31293, 31316, 31331, 31349, 31365, 31388]
```

2026-10-30 30,811 → 2026-12-02 31,388（+577）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `929ff4bcf7ad` · [字段定义](../../DATASET.md)*
