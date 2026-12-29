# datalayer/agent-runtimes

⭐ 26 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/datalayer/agent-runtimes) · [官网](https://agent-runtimes.datalayer.tech) · 组织维护

**托管 AI Agent 的 Python 服务器：运行 Agent 并以多种协议对外服务**

一个 Python 服务器，托管由 agentspec 构建的 Agent（默认 Pydantic AI），附带 MCP 工具、技能、代码沙箱与护栏；同时提供 React 组件（聊天、悬浮助手、Agent 工作区）与终端 CLI `agent`。可通过 ACP 等协议驱动 Claude Code 等编码 Agent 作为 harness。支持本地用自有模型密钥运行，或部署在 Datalayer 运行时上。会话支持恢复、分叉、导入导出，含工具审批、预算与 OpenTelemetry 监控。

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

- 支持 AG-UI、ACP、A2A、MCP 等多种 Agent 协议
- 本地自有模型密钥运行或 Datalayer 托管运行时两种部署方式
- 提供 React 聊天组件与终端 CLI 两种交互形态
- 内置护栏、工具审批、预算与 OpenTelemetry 监控

## 适用场景

- 把构建好的 Agent 以标准协议部署为服务供前端接入
- 在同一服务器上管理多 Agent 多会话并审计调用
- 通过 Shield 边界内驱动 Claude Code 等编码 Agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Agent Runtimes** runs AI agents and serves them over the protocols the agent world speaks. It is a Python server 
> L38: - Protocols: AG-UI, the Vercel AI SDK, ACP, A2A, A2UI, MCP-UI, MCP and the agent protocols.

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/agent-runtimes 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-19", "2026-12-25", "2026-12-29"]
    y-axis "stars" 23 --> 27
    line [25, 24, 25, 26, 26]
```

2026-11-30 25 → 2026-12-29 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e4ed48811a59` · [字段定义](../../DATASET.md)*
