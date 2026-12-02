# nMaroulis/protolink

⭐ 85 · Python · MIT · 推送 2026-11-07 · [GitHub](https://github.com/nMaroulis/protolink) · [官网](https://nmaroulis.github.io/protolink/) · 个人维护

**以 A2A 通信为核心的 Python 多智能体框架**

ProtoLink 是一个以 Agent-to-Agent（A2A）协议为核心原语的 Python 框架，用于构建可插拔的单智能体与多智能体系统。每个 Agent 是自包含的运行时实体，具备身份、能力、生命周期、工具与基于任务的直接通信；LLM、RAG 知识、传输、注册中心、存储、遥测等模块均为可选并通过构造器组合。基础包仅依赖 Pydantic，各集成按需安装；提供本地 mock 后端，无需模型或网络即可试用。README 说明本地命令执行在宿主机运行、不是沙箱。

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

- 原生 A2A 运行时模型（AgentCard/Task/Message/Artifact），兼容 A2A 1.0 JSON-RPC
- LLM 无关且本地优先，支持 Ollama/llama.cpp/LM Studio/vLLM 等本地后端与 JSON 回退
- 可插拔模块化设计：基础包仅依赖 Pydantic，传输/存储/遥测/认证按需安装
- MCP 工具适配器支持 stdio、Streamable HTTP 与 SSE 服务器

## 适用场景

- 构建多个智能体通过注册中心互相发现并直接交换任务的系统
- 用本地小模型运行智能体而无需改写工具与通信层
- 为编码智能体或研究助手等应用提供任务执行与恢复引擎
- 为智能体附加私有知识库并返回带引用的检索回答

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: ProtoLink is a lightweight, **A2A**-first Python framework for building **pluggable agents** and multi-agent system
> L18: The agent is the stable composition surface. Plug in only what that agent needs: an API or local **LLM**, applicati
> L176: |LLMs|OpenAI, Anthropic, Gemini, Grok, DeepSeek, Hugging Face, Ollama, llama.cpp, LM Studio, vLLM, OpenAI-compatib

## 星数曲线

```mermaid
xychart-beta
    title "nMaroulis/protolink 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-30", "2026-12-02"]
    y-axis "stars" 84 --> 88
    line [86, 87, 85, 86, 85, 86, 85]
```

2026-10-30 86 → 2026-12-02 85（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4b22795d19f4` · [字段定义](../../DATASET.md)*
