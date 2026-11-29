# ComposioHQ/composio

⭐ 31,349 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ComposioHQ/composio) · [官网](https://docs.composio.dev) · 组织维护

**为 AI agent 提供 1000+ 工具接入、认证与沙箱的 SDK**

Composio 是一个 SDK monorepo，包含 TypeScript SDK、Python SDK、CLI 与多家 agent 框架的 provider 适配器。它为 AI agent 提供 1000+ 预认证工具包、按用户的会话、认证、triggers 与沙箱；会话默认带可在运行时发现、认证、执行工具的 meta tools，每个会话还暴露托管 MCP 端点供 MCP 客户端连接。需从 dashboard 获取 COMPOSIO_API_KEY 使用；TypeScript SDK 要求 Node 22+，Python SDK 要求 Python 3.11+，采用 MIT 许可。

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

- 1000+ 预认证工具包，含认证、triggers 与沙箱
- Provider 适配器覆盖 OpenAI、Anthropic、LangChain、CrewAI、AutoGen 等框架
- 会话默认 meta tools 在运行时发现/认证/执行工具，避免加载全部工具定义
- 每个会话暴露托管 MCP 端点，CLI 提供本地工具面

## 适用场景

- 让 agent 跨 1000+ 应用执行用户意图
- 为自建 agent 框架接入统一工具层
- 用 CLI 在 shell 中搜索、执行工具并编写工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: Composio gives your AI agents 1000+ pre-authenticated toolkits, per-user sessions, authentication, triggers, and a 
> L22: This is the Composio SDK monorepo. It contains:
> L27: - **Provider adapters** for OpenAI Agents, Claude Agent SDK, Vercel AI SDK, LangChain, and more

## 星数曲线

```mermaid
xychart-beta
    title "ComposioHQ/composio 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 30661 --> 31411
    line [30764, 30776, 30791, 30811, 30832, 30844, 30864, 30723, 30981, 31017, 31036, 31048, 31061, 31071, 31086, 31113, 31147, 31164, 31185, 31208, 31219, 31236, 31271, 31293, 31316, 31331, 31349]
```

2026-10-27 30,764 → 2026-11-29 31,349（+585）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3db3657e9d6d` · [字段定义](../../DATASET.md)*
