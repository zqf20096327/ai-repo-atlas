# ac12644/langgraph-starter-kit

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ac12644/langgraph-starter-kit) · [官网](https://www.npmjs.com/package/create-langgraph-app   ) · 个人维护

**面向开发者的 LangGraph 多智能体应用脚手架，7 种模式开箱即用**

基于 TypeScript 的 LangGraph 多智能体启动套件：提供 npx CLI 交互式脚手架生成项目，内置 Supervisor、Swarm、Human-in-the-Loop、Structured Output、Research、RAG、Customer Support 七种 agent 模式。基于 LangChain createAgent 的 subagents 与 handoffs 模式实现，不依赖已停止维护的 supervisor/swarm 包。附带 Fastify HTTP 服务器（invoke/stream/resume/线程历史）、MCP 工具接入、内存/Postgres 持久化、LangSmith 追踪，支持 Docker Compose 与 Railway/Render 部署，离线测试无需 API key。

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

- npx create-langgraph-app 交互式脚手架生成含测试与类型的项目
- 7 种 agent 模式：Swarm、Supervisor、HITL、Structured Output、Research、RAG、Customer Support
- 6 家 LLM 提供商经单个环境变量切换，含本地 Ollama
- MCP 工具接入（stdio/http 传输）与 Fastify SSE 流式服务器

## 适用场景

- 快速生成一个多智能体项目的起点再自行扩展
- 搭建带人工审批环节的智能体工作流
- 基于自有文档构建 RAG 问答应用
- 部署客服路由类多智能体服务

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L23: Building multi-agent systems with LangGraph means writing the same boilerplate over and over — setting up superviso
> L51: |**CLI**|Scaffolder|`npx create-langgraph-app` — interactive project generator|
> L52: |**Providers**|6 LLM Providers|OpenAI, Anthropic, Google, Groq, DeepSeek, Ollama — switch with one env var|

## 星数曲线

```mermaid
xychart-beta
    title "ac12644/langgraph-starter-kit 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-03 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `63843da0fa5e` · [字段定义](../../DATASET.md)*
