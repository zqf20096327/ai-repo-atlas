# hybroai/a2a-adapter

⭐ 112 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/hybroai/a2a-adapter) · [官网](https://pypi.org/project/a2a-adapter/) · 组织维护

**把各类 agent 封装为 A2A 协议服务器的 Python SDK 与 CLI**

通过官方 A2A SDK 处理 AgentCard 生成、JSON-RPC、任务生命周期与流式输出，将 agent CLI、本地 agent、工作流引擎与 Python agent 框架封装在 A2A 协议之后。两种使用方式：作为 SDK 在代码中包装自有 agent（serve_agent 一行启动），或作为 CLI 将 Claude Code、Codex 等本地 agent 一条命令挂为 A2A 服务器。默认绑定 127.0.0.1，远程暴露需 auth_token；推送通知默认关闭，对私有/元数据地址的推送 URL 有校验。需 Python 3.11+，被包装的 agent 需自行安装。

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

- 支持 14 类适配器：Claude Code、Codex、Antigravity CLI、Pi、omp、OpenClaw、n8n、LangGraph、LangChain、CrewAI、Ollama、Hermes Agent、DeepSeek Harness、Python callable
- SDK 与 CLI 双形态：代码包装或一条命令将本地 agent 挂为 A2A 服务器
- 自动生成 Agent Card（/.well-known/agent-card.json），支持流式输出
- 图像输入支持（多款 agent，默认关闭，带格式与大小限制）

## 适用场景

- 为自己的 agent 框架添加 A2A 协议支持
- 把 Claude Code、Codex 等本地 agent 无代码地暴露为 A2A 服务器
- 在多个 agent 框架间以统一协议互操作

## 场景标签

 · 领域:AI 基础设施/Agent 协议适配

## 证据(README 行号)

> L10: `a2a-adapter` wraps agent CLIs, local agents, workflow engines, and Python agent
> L11: frameworks behind the A2A (Agent-to-Agent) Protocol.
> L15: Works with Claude Code, Codex, Antigravity CLI, Pi, omp, OpenClaw, n8n, LangGraph, LangChain,

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/a2a-adapter 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-17"]
    y-axis "stars" 106 --> 113
    line [107, 108, 109, 110, 112, 112]
```

2026-11-18 107 → 2026-12-17 112（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `60f16f33f962` · [字段定义](../../DATASET.md)*
