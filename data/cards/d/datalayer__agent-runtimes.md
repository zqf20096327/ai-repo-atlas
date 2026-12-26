# datalayer/agent-runtimes

⭐ 26 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/datalayer/agent-runtimes) · [官网](https://agent-runtimes.datalayer.tech) · 组织维护

**托管运行 AI Agent 的 Python 服务器与配套前端组件**

一个 Python 服务器，读取 agentspecs（默认基于 Pydantic AI）构建的 agent 并通过多种协议对外提供服务，附带 MCP 工具、skills、代码沙箱与 guardrails；同时提供 React 聊天/悬浮助手组件与终端 CLI `agent`。可将 Claude Code 等编码 agent 作为 harness 驱动。支持本地用自己的模型 key 运行，或在 Datalayer 托管运行时上运行。安装方式为 pip/npm，许可为 BSD 3-Clause。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python 服务器托管 agentspecs 构建的 agent，带 MCP 工具、skills、代码沙箱与 guardrails
- 支持 AG-UI、ACP、A2A、MCP 等多种 agent 协议对外服务
- 提供 React 聊天组件与终端 CLI `agent`，支持多会话管理（恢复/分叉/导入导出）
- 可将 Claude Code、Codex、OpenCode 等作为 harness 驱动，带审计与追踪

## 适用场景

- 把 Pydantic AI 构建的 agent 通过标准协议部署为服务
- 在本地用自己的模型 key 运行带 guardrails 的 agent 会话
- 在网页中嵌入 React 聊天组件与 agent 工作区
- 统一管理多个 agent 会话并导出导入

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Agent Runtimes** runs AI agents and serves them over the protocols the agent world speaks. It is a Python server 
> L38: - Protocols: AG-UI, the Vercel AI SDK, ACP, A2A, A2UI, MCP-UI, MCP and the agent protocols.

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/agent-runtimes 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23 --> 27
    line [25, 24, 25, 26, 26]
```

2026-11-27 25 → 2026-12-26 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7ebe4d5def55` · [字段定义](../../DATASET.md)*
