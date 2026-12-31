# nMaroulis/protolink

⭐ 85 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/nMaroulis/protolink) · [官网](https://nmaroulis.github.io/protolink/) · 个人维护

**A2A 优先的 Python 多智能体框架：可插拔构建自主 agent**

A2A-first 的 Python 框架，将每个 Agent 视为带身份、能力、生命周期、工具与任务通信的自包含运行时实体，而非围绕模型调用链组织应用。核心运行时模型（AgentCard/Task/Message/Part/Artifact）基于 A2A 0.3 构建并可与 A2A 1.0 JSON-RPC 对接。基础包仅依赖 Pydantic，LLM、RAG、MCP 工具、传输、注册表、存储、遥测等模块均可选可替换；支持 Swarm 多智能体协作与 mesh 注册发现。提供 SwarmBudget 步数预算、durable 执行恢复等有界工作流机制；本地命令执行非沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 A2A 运行时模型，a2a=True 可与标准 A2A 1.0 JSON-RPC 对等端通信
- LLM-agnostic 且 local-first：JSON fallback 支持 Ollama/llama.cpp/vLLM 等本地后端
- 基础包仅一个运行时依赖（Pydantic），所有集成按需安装
- Swarm 五种协作策略与 agent mesh 注册发现

## 适用场景

- 构建可通过 HTTP/gRPC 互通信的多智能体系统
- 基于本地小模型（Ollama 等）离线运行 agent 应用
- 为编程 agent 等应用提供命令执行、文件编辑与恢复的引擎
- 通过注册表实现跨进程/跨机器的 agent 发现与任务委派

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: ProtoLink is a lightweight, **A2A**-first Python framework for building **pluggable agents** and multi-agent system
> L18: The agent is the stable composition surface. Plug in only what that agent needs: an API or local **LLM**, applicati
> L22: The base package has one runtime dependency: Pydantic. HTTP servers, gRPC, hosted model SDKs, MCP, telemetry provid

## 星数曲线

```mermaid
xychart-beta
    title "nMaroulis/protolink 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-17", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 83 --> 87
    line [85, 86, 85, 84, 85, 85]
```

2026-12-02 85 → 2026-12-31 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e3a59c51875e` · [字段定义](../../DATASET.md)*
