# ComposioHQ/composio

⭐ 31,741 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ComposioHQ/composio) · [官网](https://docs.composio.dev) · 组织维护

**为 AI agent 提供 2500+ 工具集成、托管认证与沙箱执行的 SDK**

Composio 是面向 AI agent 的集成层 SDK monorepo，含 TypeScript SDK、Python SDK、CLI 及 provider 适配器。它为 agent 提供 2000+ 预认证工具集、按用户的会话、认证、触发器与沙箱执行环境；会话默认带可在运行时发现、认证、执行工具的 meta 工具，避免将全部工具定义载入上下文。每个会话可暴露托管 MCP 端点供 MCP 客户端连接。需要从 dashboard 获取 COMPOSIO_API_KEY。TypeScript SDK 要求 Node 22+，Python SDK 支持 Python 3.11+，许可证为 MIT。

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

- 2000+ 预认证工具集与沙箱执行
- 会话级 meta 工具实现运行时工具发现、认证与执行
- 托管 MCP 端点，供 Claude、Cursor 等 MCP 客户端连接
- 覆盖 OpenAI Agents、LangChain、CrewAI 等 17+ 框架的 provider 适配器

## 适用场景

- 让 agent 跨 2000+ 应用执行用户意图
- 为 agent 框架统一接入第三方工具与托管认证
- 通过 MCP 将工具面暴露给 Cursor、Claude Code 等客户端
- 用 CLI 在 shell 中搜索、执行工具并编写工作流脚本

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 31226 --> 31775
    line [31271, 31293, 31316, 31331, 31349, 31365, 31388, 31398, 31415, 31437, 31445, 31469, 31494, 31537, 31548, 31557, 31571, 31589, 31605, 31613, 31631, 31644, 31661, 31680, 31701, 31719, 31730]
```

2026-11-25 31,271 → 2026-12-24 31,730（+459）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ddf78a643fe2` · [字段定义](../../DATASET.md)*
