# hybroai/a2a-adapter

⭐ 108 · Python · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/hybroai/a2a-adapter) · [官网](https://pypi.org/project/a2a-adapter/) · 组织维护

**把各类 agent CLI 与 Python 框架包装为 A2A 协议服务器的 SDK**

提供 Python SDK 与 CLI 两种形态：SDK 侧以几行代码将自定义 agent 或 LangChain/LangGraph/CrewAI 等框架包装为 A2A 服务器；CLI 侧一条命令把 Claude Code、Codex、Antigravity、Pi、OpenClaw、DeepSeek Harness 等本地 agent CLI 挂到 A2A 协议。协议层（AgentCard、JSON-RPC、任务生命周期、流式）经由官方 A2A SDK 处理，支持 token 鉴权、push 通知 URL 过滤、按 contextId 的会话持久化。要求 Python 3.11+，且被包装的 agent 需用户自行安装。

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

- 支持 13 种适配器：Claude Code、Codex、LangGraph、CrewAI、Ollama、Python callable 等
- 通过官方 A2A SDK 处理 AgentCard、JSON-RPC、任务生命周期与流式
- CLI 一条命令将本地 agent CLI 挂为 A2A 服务器
- 提供 auth_token 鉴权、push URL 安全过滤与每 contextId 的会话恢复

## 适用场景

- 让自研 agent 以 A2A 协议被其他 agent 发现和调用
- 把本地已装的 Claude Code/Codex 等以服务器形式暴露给 agent 生态
- 在 LangChain/CrewAI 工作流上提供标准化的跨 agent 通信接口

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `a2a-adapter` wraps agent CLIs, local agents, workflow engines, and Python agent
> L12: It handles AgentCard generation, JSON-RPC, task lifecycle, and streaming through

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/a2a-adapter 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-18", "2026-11-19", "2026-12-01"]
    y-axis "stars" 101 --> 109
    line [102, 103, 102, 105, 106, 107, 108, 108]
```

2026-10-29 102 → 2026-12-01 108（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `a68bd4de2b48` · [字段定义](../../DATASET.md)*
