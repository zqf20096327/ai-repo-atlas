# hybroai/a2a-adapter

⭐ 116 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/hybroai/a2a-adapter) · [官网](https://pypi.org/project/a2a-adapter/) · 组织维护

**把任意 AI agent 封装为 A2A 协议服务器的适配 SDK**

a2a-adapter 将 agent CLI、本地 agent、工作流引擎与 Python agent 框架封装在 A2A（Agent-to-Agent）协议之后，基于官方 A2A SDK 处理 AgentCard 生成、JSON-RPC、任务生命周期与流式输出，适配器只需调用底层 agent。提供两种用法：Python SDK（pip 安装，代码中调用 serve_agent）与 CLI（uv tool/pipx 安装，一条命令把 Claude Code 等本地 agent 变为 A2A 服务器）。限制：单租户封装，auth_token 为共享密钥，非多用户认证；多数内置适配器仅读取文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 16 种适配器，覆盖 Claude Code、Codex、CrewAI、LangGraph、n8n 等
- SDK 与 CLI 两种用法，CLI 一条命令启动本地 agent 的 A2A 服务器
- 自动生成 Agent Card（/.well-known/agent-card.json）
- 支持 auth_token 认证与 to_a2a 挂载到已有 ASGI 应用

## 适用场景

- 把已有 agent 暴露为 A2A 协议服务器供其他 agent 调用
- 不写代码将本地 Claude Code/Codex 接入 A2A 网络
- 为多框架 agent 项目统一添加 A2A 协议支持

## 场景标签

 · 领域:AI 基础设施/Agent 协议

## 证据(README 行号)

> L10: `a2a-adapter` wraps agent CLIs, local agents, workflow engines, and Python agent
> L11: frameworks behind the A2A (Agent-to-Agent) Protocol.
> L15: Works with Claude Code, Codex, Antigravity CLI, Pi, omp, OpenClaw, n8n, LangGraph, LangChain,

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/a2a-adapter 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 108 --> 117
    line [109, 110, 112, 113, 114, 116, 116]
```

2026-12-04 109 → 2027-01-02 116（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `169ce5533190` · [字段定义](../../DATASET.md)*
