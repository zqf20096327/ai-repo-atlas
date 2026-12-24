# hybroai/a2a-adapter

⭐ 114 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/hybroai/a2a-adapter) · [官网](https://pypi.org/project/a2a-adapter/) · 组织维护

**把各类 AI agent 封装为 A2A 协议服务器的 SDK 与 CLI**

a2a-adapter 通过官方 A2A SDK 处理 AgentCard 生成、JSON-RPC、任务生命周期与流式输出，将 agent CLI、本地 agent、工作流引擎和 Python agent 框架封装为 A2A 服务器。提供两种用法：Python SDK（pip 安装，按框架装 extras，几行代码用 serve_agent 起服务）和 CLI（uv tool/pipx 安装，一条命令把 Claude Code、Pi 等本地 agent 暴露为 A2A 服务器）。需要 Python 3.11+；不安装被封装的 agent 本身；远程暴露需自行绑定 0.0.0.0 并配 auth_token。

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

- 支持 14 种适配器：Claude Code、Codex、Antigravity CLI、Pi、omp、OpenClaw、n8n、LangGraph、LangChain、CrewAI、Ollama、Hermes Agent、DeepSeek Harness 及自定义 Python 函数
- 自动生成 AgentCard 并提供 /.well-known/agent-card.json 端点
- CLI 一条命令将本地 agent 作为 A2A 服务器启动，支持 -- 透传底层 agent 参数
- 图片输入支持（PNG/JPEG 等格式、大小与数量限制可配置）

## 适用场景

- 让自研 Python agent 或工作流引擎对外提供 A2A 协议接口
- 把本地 Claude Code/Pi 等 CLI agent 一键挂到 A2A 服务器供客户端调用
- 在 n8n/LangGraph 等已有框架项目上加 A2A 接入能力

## 场景标签

 · 领域:AI 基础设施/agent 协议适配

## 证据(README 行号)

> L7: **Make any AI agent an A2A Protocol server: a few lines of Python for your own
> L10: `a2a-adapter` wraps agent CLIs, local agents, workflow engines, and Python agent
> L11: frameworks behind the A2A (Agent-to-Agent) Protocol.

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/a2a-adapter 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 107 --> 115
    line [108, 109, 110, 112, 113, 114, 114]
```

2026-11-25 108 → 2026-12-24 114（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b2506e13215c` · [字段定义](../../DATASET.md)*
