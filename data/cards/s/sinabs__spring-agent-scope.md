# sinabs/spring-agent-scope

⭐ 102 · Java · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/sinabs/spring-agent-scope) · 组织维护 · 中文 README

**基于 AgentScope Java 2.0 的 Spring Boot agent 服务工程实践项目**

Yoke 是友客AI的开源项目，以逐课方式把 AgentScope Java V2 集成进 Spring Boot，解决多轮会话的真实工程问题：每次请求构建临时 agent 并在用后关闭，会话历史存 Redis 按 (userId, sessionId) 隔离、跨重启保留并自动压缩；提供 SSE 流式端点（AG-UI 协议）、内置工具与知识库检索工具、MCP 接入，以及默认关闭的 A2A/Nacos 互操作。当前无认证，userId 由调用方自报，同会话并发请求未做串行化。需 JDK 25 与 Docker。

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

- 每请求临时 agent + Redis 会话历史（隔离、共享、自动压缩）
- POST /api/chat/stream 以 AG-UI 协议经 SSE 推送推理过程
- 工具、知识库检索（带稳定引文 id）、外部 MCP、两个子 agent
- 模型经 AgentScope 官方 starter 接入 OpenAI 兼容 API、Anthropic、Gemini、Ollama

## 适用场景

- 学习如何把 AgentScope Java 集成到生产级 Spring Boot 服务
- 搭建带会话隔离与流式输出的多轮对话 agent 服务
- 参考多副本部署下会话历史存 Redis 的实现方案

## 场景标签

`聊天机器人` `教程课程` · 领域:对话与助手

## 证据(README 行号)

> L14: **Yoke** · AgentHarness: a monolithic agent service built on Spring Boot and AgentScope Java (V2).
> L29: - Every request builds a temporary `HarnessAgent` and closes it afterwards. Conversation history lives in Redis, so
> L32: - Models are plugged in through the official AgentScope starters: OpenAI-compatible APIs (works with DashScope, Dee

## 星数曲线

```mermaid
xychart-beta
    title "sinabs/spring-agent-scope 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-09", "2026-12-16", "2026-12-19"]
    y-axis "stars" 97 --> 103
    line [98, 99, 100, 101, 102, 102]
```

2026-11-20 98 → 2026-12-19 102（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `e3c5965e5291` · [字段定义](../../DATASET.md)*
