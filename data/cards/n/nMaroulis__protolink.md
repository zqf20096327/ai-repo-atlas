# nMaroulis/protolink

⭐ 84 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nMaroulis/protolink) · [官网](https://nmaroulis.github.io/protolink/) · 个人维护

**A2A 优先的 Python agent 框架：构建可插拔多智能体系统**

以 A2A 协议为架构核心的轻量 Python 框架，把每个 Agent 视为带身份、能力、生命周期、工具与任务通信的独立运行时实体。所有模块可插拔：LLM、RAG 知识、MCP 工具、传输、注册表、存储、遥测、鉴权均可选可替换，基座包仅依赖 Pydantic。支持 Swarm 编排、注册表发现、HTTP/SSE/WebSocket/gRPC 传输，本地优先设计支持无网络离线运行，LLM 后端可换不需改写 agent。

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

- A2A 原生运行时模型（AgentCard/Task/Message/Part/Artifact）
- 仅 Pydantic 一个运行时依赖，集成按需安装
- 本地优先：Ollama/llama.cpp/vLLM 等本地后端 + JSON fallback
- Swarm 编排与注册表 agent mesh 发现机制
- MCP 工具适配器支持 stdio/Streamable HTTP/SSE

## 适用场景

- 搭建 agent 间通过 A2A 协议直接通信的多智能体系统
- 基于本地/自托管小模型构建代码执行 agent
- 跨进程或跨机器部署可互相发现调用的 agent mesh
- 为研究助手、数据处理等应用组合可插拔 agent 模块

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: ProtoLink is a lightweight, **A2A**-first Python framework for building **pluggable agents** and multi-agent system
> L18: The agent is the stable composition surface. Plug in only what that agent needs: an API or local **LLM**, applicati
> L206: |LLMs|OpenAI, Anthropic, Gemini, Grok, DeepSeek, Hugging Face, Ollama, llama.cpp, LM Studio, vLLM, OpenAI-compatib

## 星数曲线

```mermaid
xychart-beta
    title "nMaroulis/protolink 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-12", "2026-12-17", "2026-12-27", "2026-12-28"]
    y-axis "stars" 83 --> 87
    line [85, 86, 85, 86, 85, 84, 84]
```

2026-11-29 85 → 2026-12-28 84（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c8c42ee92345` · [字段定义](../../DATASET.md)*
