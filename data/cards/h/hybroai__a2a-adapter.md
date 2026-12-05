# hybroai/a2a-adapter

⭐ 109 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/hybroai/a2a-adapter) · [官网](https://pypi.org/project/a2a-adapter/) · 组织维护

**把各种 agent 框架与本地 agent 包装成 A2A 协议服务器的 SDK/CLI**

a2a-adapter 通过官方 A2A SDK 处理 AgentCard 生成、JSON-RPC、任务生命周期与流式输出，把 agent CLI、本地 agent、工作流引擎和 Python agent 框架统一暴露为 A2A 服务器。提供两种用法：Python SDK 在代码中包裹自建 agent（serve_agent/to_a2a），CLI 用一条命令启动 Claude Code、Pi 等既有本地 agent，无需写代码。支持 127.0.0.1 默认绑定、auth_token 鉴权、推送通知（默认关闭）与每请求超时；被包裹的 agent 需自行安装并登录。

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

- Python SDK 与 CLI 两种接入方式，几行代码或一条命令即可暴露 A2A 服务器
- 支持 15 类适配器（Claude Code、Codex、LangGraph、CrewAI、Ollama、Python callable 等）
- 基于官方 A2A SDK 处理 AgentCard、JSON-RPC、任务生命周期与流式传输
- 内置鉴权、推送通知 URL 校验、超时取消与进程清理机制

## 适用场景

- 让自研 Python agent 兼容 A2A 协议被其他 agent 调用
- 把本地已有的 Claude Code/Pi 等 agent 一条命令变成 A2A 服务器
- 在多 agent 系统中通过统一协议接入不同框架的 agent

## 场景标签

 · 领域:AI 基础设施/agent 协议适配

## 证据(README 行号)

> L10: `a2a-adapter` wraps agent CLIs, local agents, workflow engines, and Python agent
> L11: frameworks behind the A2A (Agent-to-Agent) Protocol.
> L13: the official A2A SDK, so your adapter only needs to invoke the underlying agent.

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/a2a-adapter 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-18", "2026-11-19", "2026-12-04", "2026-12-05"]
    y-axis "stars" 101 --> 110
    line [103, 102, 105, 106, 107, 108, 109, 109]
```

2026-11-02 103 → 2026-12-05 109（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `71f37dc7f7a8` · [字段定义](../../DATASET.md)*
