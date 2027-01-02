# datalayer/agent-runtimes

⭐ 26 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/datalayer/agent-runtimes) · [官网](https://agent-runtimes.datalayer.tech) · 组织维护

**托管 AI Agent 的 Python 运行时：以多种协议对外服务**

一个 Python 服务器运行时，托管由 agentspecs 构建的 Agent（默认基于 Pydantic AI），并附带 MCP 工具、技能、代码沙箱与护栏；同时提供 React 聊天组件与 `agent` 终端 CLI。它可驱动 Claude Code 等原生 Agent 作为 harness，支持在本地用自己的模型密钥运行，或在 Datalayer 运行时上运行。通过 AG-UI、ACP、A2A、MCP 等多种 Agent 协议对外提供服务，文档位于 agent-runtimes.datalayer.tech。许可为 BSD 3-Clause。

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

- Python 服务器托管基于 agentspecs 的 Agent（默认 Pydantic AI），附带 MCP 工具、技能、沙箱与护栏
- 支持 AG-UI、ACP、A2A、MCP 等多种 Agent 协议
- 提供 React 聊天组件与 `agent` CLI 终端
- 可驱动 Claude Code、Codex、OpenCode 等作为 harness

## 适用场景

- 在本地用自己的模型密钥托管并服务 AI Agent
- 将 Agent 嵌入网页通过聊天组件交互
- 通过多种协议与外部 Agent 客户端对接

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Agent Runtimes** runs AI agents and serves them over the protocols the agent world speaks. It is a Python server 
> L38: - Protocols: AG-UI, the Vercel AI SDK, ACP, A2A, A2UI, MCP Apps, MCP and the agent protocols.

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/agent-runtimes 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-19", "2026-12-25", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [25, 24, 25, 26, 26]
```

2026-12-04 25 → 2027-01-02 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `164ce5450722` · [字段定义](../../DATASET.md)*
