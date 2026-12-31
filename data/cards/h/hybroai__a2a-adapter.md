# hybroai/a2a-adapter

⭐ 116 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hybroai/a2a-adapter) · [官网](https://pypi.org/project/a2a-adapter/) · 组织维护

**把各类 AI agent 封装为 A2A 协议服务器的 Python SDK/CLI**

通过官方 A2A SDK 提供 AgentCard 生成、JSON-RPC、任务生命周期与流式传输，将 agent CLI、本地 agent、工作流引擎和 Python agent 框架封装为 A2A Protocol 服务器。提供两种使用方式：Python SDK（serve_agent 几行代码接入自有 agent）与 CLI（一条命令把 Claude Code、Pi 等本地 agent 暴露为 A2A 服务）。限制：单租户设计，auth_token 为共享密钥而非多用户认证；多数内置适配器仅读取文本，除非启用附件。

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

- 支持 14 种适配器（Claude Code、Codex、LangGraph、CrewAI、Ollama 等），多数支持流式输出
- SDK 与 CLI 双形态：pip extras 按框架安装，或 uv tool/pipx 一条命令启动
- 自动生成 Agent Card（/.well-known/agent-card.json），可挂载到现有 ASGI 应用
- 支持 auth_token 共享密钥鉴权与 --executable 指定 agent 路径

## 适用场景

- 把自己写的 Python agent 几行代码接入 A2A 协议生态
- 把本地 Claude Code/Codex 等 CLI agent 以一条命令暴露为 A2A 服务器
- 为 LangChain/LangGraph/CrewAI 框架应用添加 A2A 服务能力
- 在 upstream 网关后部署多租户 agent 服务时做协议转换

## 场景标签

 · 领域:LLM 基础设施/Agent 协议适配

## 证据(README 行号)

> L10: `a2a-adapter` wraps agent CLIs, local agents, workflow engines, and Python agent
> L13: the official A2A SDK, so your adapter only needs to invoke the underlying agent.
> L15: Works with Claude Code, Codex, Antigravity CLI, Pi, omp, OpenClaw, n8n, LangGraph, LangChain,

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/a2a-adapter 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 107 --> 117
    line [108, 109, 110, 112, 113, 114, 116, 116]
```

2026-12-02 108 → 2026-12-31 116（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c4fe76dadcb0` · [字段定义](../../DATASET.md)*
