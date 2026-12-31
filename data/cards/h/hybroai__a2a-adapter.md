# hybroai/a2a-adapter

⭐ 116 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hybroai/a2a-adapter) · [官网](https://pypi.org/project/a2a-adapter/) · 组织维护

**把各类 AI agent 封装为 A2A 协议服务器的 SDK 与 CLI**

提供 Python SDK 与 CLI 两种方式，将 agent CLI、本地 agent、工作流引擎与 Python agent 框架封装为 A2A (Agent-to-Agent) 协议服务器。通过官方 A2A SDK 处理 AgentCard 生成、JSON-RPC、任务生命周期与流式输出，适配器只需调用底层 agent。内置 14 种适配器（Claude Code、Codex、LangGraph、CrewAI、Ollama 等）并支持自定义 Python 函数；默认绑定 127.0.0.1，远程访问需配置 token，推送通知默认关闭。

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

- SDK 方式几行代码将自有 agent 暴露为 A2A 服务器（serve_agent + 自动生成 Agent Card）
- CLI 一条命令将 Claude Code、Pi 等本地 agent 上线为 A2A 服务，无需写代码
- 内置 14 种适配器，覆盖 agent CLI、框架与工作流引擎，部分支持流式输出
- 基于官方 A2A SDK 处理 JSON-RPC、任务生命周期与流式传输

## 适用场景

- 把自己写的 Python agent 接入 A2A 协议供其他 agent 调用
- 把本地 Claude Code 等 CLI agent 一键暴露为 A2A 服务器
- 在现有 ASGI 应用中挂载 A2A 服务（to_a2a）

## 场景标签

 · 领域:AI 基础设施/agent 协议适配

## 证据(README 行号)

> L10: `a2a-adapter` wraps agent CLIs, local agents, workflow engines, and Python agent
> L13: the official A2A SDK, so your adapter only needs to invoke the underlying agent.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `37ee5695f712` · [字段定义](../../DATASET.md)*
