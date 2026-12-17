# neuron-core/neuron-ai

⭐ 2,207 · PHP · MIT · 推送 2026-12-17 · [GitHub](https://github.com/neuron-core/neuron-ai) · [官网](https://neuron-ai.dev) · 组织维护

**PHP 生态的 AI Agent 框架：用组件构建生产级智能体应用**

面向 PHP 开发者的 Agent 编排框架，覆盖从 LLM 接口、数据加载、多 Agent 编排到监控调试的开发全周期。核心机制包括扩展 Agent 类自动获得 memory、tools 与 RAG 能力，Workflow 支持事件驱动、checkpointing、human-in-the-loop、流式输出、AG-UI/Vercel AI SDK 等 UI 协议、MCP 连接器与异步执行；一行代码切换 LLM 供应商。依赖 PHP ^8.1，通过 Composer 安装，测试环境用 Docker Compose 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行代码切换 17 个 LLM 供应商（含 Ollama、Bedrock、DashScope 等）
- Workflow 支持事件驱动、checkpointing、human-in-the-loop 与异步执行
- MCP 连接器直接接入 MCP 服务器暴露的工具
- 提供 make:agent / make:rag 脚手架命令与 AI 辅助开发（Skills/MCP server）

## 适用场景

- 在 PHP 应用中集成带记忆与工具调用的对话 Agent
- 构建检索增强问答系统（RAG + 向量库）
- 用 Workflow 编排需要人工审批的多 Agent 生产流程
- 让 Agent 只读/受控地查询与更新业务数据库

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L14: Neuron is a PHP framework for creating and orchestrating AI Agents. It allows you to integrate AI entities into you
> L128: With Neuron, you can switch between LLM providers with just one line of code, without any impact on your agent imp
> L236: to use all the Neuron components like AI providers, embeddings, data loaders, chat history, vector store, etc.,

## 星数曲线

```mermaid
xychart-beta
    title "neuron-core/neuron-ai 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2174 --> 2207
    line [2176, 2178, 2177, 2179, 2181, 2182, 2184, 2185, 2186, 2185, 2187, 2190, 2191, 2193, 2194, 2197, 2198, 2202, 2203, 2205, 2205]
```

2026-11-18 2,176 → 2026-12-17 2,205（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `fb05b1d4995d` · [字段定义](../../DATASET.md)*
