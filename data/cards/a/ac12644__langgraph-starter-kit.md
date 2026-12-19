# ac12644/langgraph-starter-kit

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-11-19 · [GitHub](https://github.com/ac12644/langgraph-starter-kit) · [官网](https://www.npmjs.com/package/create-langgraph-app   ) · 个人维护

**LangGraph 多智能体应用脚手架：一键生成可运行项目**

基于 LangGraph 的 TypeScript 起步套件，提供 CLI 脚手架（npx create-langgraph-app）生成含测试、类型与 Fastify 服务器的项目，或克隆包含全部 7 种模式的完整套件：Supervisor、Swarm、人机协同（HITL）、结构化输出、Research、RAG、客服机器人。支持 6 个 LLM 提供商经环境变量切换，通过 MCP 接入外部工具，HTTP 服务器提供 invoke、SSE 流式、resume 与线程历史接口，内置内存/Postgres 持久化、LangGraph Studio 调试、LangSmith 追踪与 66 个 vitest 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 种 agent 模式：Supervisor、Swarm、HITL、结构化输出、Research、RAG、客服
- 6 个 LLM 提供商经一个环境变量切换，Ollama 可本地运行
- MCP 集成外部工具，支持 stdio 与 http 传输
- Fastify 服务器提供 invoke、SSE 流式、resume 与线程历史

## 适用场景

- 快速生成多智能体项目骨架开始开发
- 在本地用 Ollama 无 API key 跑通 RAG 流程
- 需要人工审批环节的高风险操作 agent（删除、支付）
- 搭建多域路由的客服机器人系统

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L23: Building multi-agent systems with LangGraph means writing the same boilerplate over and over — setting up superviso
> L52: |**Providers**|6 LLM Providers|OpenAI, Anthropic, Google, Groq, DeepSeek, Ollama — switch with one env var|

## 星数曲线

```mermaid
xychart-beta
    title "ac12644/langgraph-starter-kit 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-20 27 → 2026-12-19 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2fa020929009` · [字段定义](../../DATASET.md)*
