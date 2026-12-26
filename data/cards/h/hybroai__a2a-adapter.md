# hybroai/a2a-adapter

⭐ 114 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/hybroai/a2a-adapter) · [官网](https://pypi.org/project/a2a-adapter/) · 组织维护

**把任意 AI agent 包装成 A2A 协议服务器的 SDK 与 CLI**

通过官方 A2A SDK 提供 AgentCard 生成、JSON-RPC、任务生命周期与流式输出，将 agent CLI、本地 agent、工作流引擎和 Python agent 框架封装为 A2A (Agent-to-Agent) 协议服务器。提供两种用法：Python SDK（几行代码接入自有 agent，可按框架安装 extras）与 CLI（一条命令把 Claude Code、Pi 等本地 agent 暴露为 A2A 服务）。需 Python 3.11+；不负责安装被包装的 agent；默认绑定 127.0.0.1，远程访问需自行配置 token；多数内置适配器仅读取文本，附件需适配器显式启用。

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

- Python SDK 与 CLI 两种接入方式，auto 生成 Agent Card（/.well-known/agent-card.json）
- 内置 14+ 适配器：Claude Code、Codex、Antigravity CLI、Pi、n8n、LangGraph、CrewAI、Ollama 等
- 支持流式输出（部分适配器）、认证 token、ASGI 挂载（to_a2a）
- 支持 Python callable 与自定义类的扩展适配器

## 适用场景

- 把自己写的 agent 几行代码暴露为 A2A 协议服务器
- 把本地 CLI agent（如 Claude Code、Pi）无代码地发布到 A2A
- 在多 agent 体系中让不同框架的 agent 通过 A2A 互操作

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `a2a-adapter` wraps agent CLIs, local agents, workflow engines, and Python agent
> L11: frameworks behind the A2A (Agent-to-Agent) Protocol.
> L12: It handles AgentCard generation, JSON-RPC, task lifecycle, and streaming through
> L13: the official A2A SDK, so your adapter only needs to invoke the underlying agent.

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/a2a-adapter 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-23", "2026-12-26"]
    y-axis "stars" 107 --> 115
    line [108, 109, 110, 112, 113, 114, 114]
```

2026-11-27 108 → 2026-12-26 114（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9fba90858d47` · [字段定义](../../DATASET.md)*
