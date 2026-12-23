# ComposioHQ/composio

⭐ 31,719 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ComposioHQ/composio) · [官网](https://docs.composio.dev) · 组织维护

**为 AI agent 提供工具调用、认证与沙箱的 SDK 平台**

Composio 是一个 SDK monorepo，为构建 AI agent 提供 2000+ 预认证工具包、用户级会话、触发器、认证管理与沙箱执行环境；会话默认提供可在运行时发现、认证并执行工具的元工具，避免把数百条工具定义载入上下文。提供 TypeScript 与 Python 双 SDK、命令行 CLI（search/execute/link/run），并通过 provider 适配层对接多种 agent 框架；每个会话还可暴露托管 MCP 端点供 MCP 客户端连接。需从 dashboard 获取 COMPOSIO_API_KEY。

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

- 2000+ 预认证工具包与用户级会话管理
- 会话元工具在运行时发现/认证/执行工具，减少上下文占用
- provider 适配层覆盖 OpenAI Agents、Claude Agent SDK、LangChain、CrewAI、AutoGen 等框架
- 每个会话可暴露托管 MCP 端点

## 适用场景

- 让 agent 跨多个应用执行操作而无需自行处理各应用认证
- 在不把全部工具定义塞入上下文的前提下扩展 agent 可用工具
- 通过 MCP 端点让 Claude/Cursor 等客户端使用工具集
- 用 CLI 从 shell 搜索、执行工具并编写工作流脚本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: Composio gives your AI agents 2000+ pre-authenticated toolkits, per-user sessions, authentication, triggers, and a 
> L27: - **Provider adapters** for OpenAI Agents, Claude Agent SDK, Vercel AI SDK, LangChain, and more
> L79: A provider adapts Composio tools to your agent framework's native tool format:

## 星数曲线

```mermaid
xychart-beta
    title "ComposioHQ/composio 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 31188 --> 31767
    line [31236, 31271, 31293, 31316, 31331, 31349, 31365, 31388, 31398, 31415, 31437, 31445, 31469, 31494, 31537, 31548, 31557, 31571, 31589, 31605, 31613, 31631, 31644, 31661, 31680, 31701, 31719]
```

2026-11-24 31,236 → 2026-12-23 31,719（+483）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `10d9626ef1df` · [字段定义](../../DATASET.md)*
