# sinabs/spring-agent-scope

⭐ 102 · Java · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/sinabs/spring-agent-scope) · 组织维护 · 中文 README

**基于 AgentScope Java 与 Spring Boot 的可运行 Agent 服务教程项目**

Yoke 是友客AI开源的单体 Agent 服务（harness），每课解决一个生产工程问题：每请求新建临时 Agent 并在结束后关闭，会话历史按 (userId, sessionId) 存入 Redis，长对话自动压缩；提供 /api/chat 多轮对话与基于 AG-UI 协议的 SSE 流式端点，内置天气、计算器、笔记、知识库检索（带稳定引用）与子 Agent，可按需开启 A2A 服务与 Nacos 注册。配套系列教程逐课讲解，并记录未验证的边界与踩坑。生产环境缺少 API key 会拒绝启动；尚无身份认证。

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

- 每请求新建并关闭临时 Agent，历史按 (userId, sessionId) 隔离存于 Redis
- AG-UI 协议的 SSE 流式端点，服务端保管历史、仅接受最后一条用户消息
- 内置工具、知识库检索（稳定引用 id）、MCP 接入与两个子 Agent
- 模型通过 AgentScope 官方 starter 接入，切换模型只需改依赖与配置

## 适用场景

- 学习如何把 AgentScope Java 落地为真实可运行的服务
- 搭建带会话隔离与 Redis 持久化的多轮对话后端
- 给 Agent 加 SSE 流式输出与工具调用
- 需要 A2A 互操作或 Nacos 注册发现的场景

## 场景标签

`教程课程` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14: **Yoke** · AgentHarness: a monolithic agent service built on Spring Boot and AgentScope Java (V2).
> L29: - Every request builds a temporary `HarnessAgent` and closes it afterwards. Conversation history lives in Redis, so
> L32: - Models are plugged in through the official AgentScope starters: OpenAI-compatible APIs (works with DashScope, Dee

## 星数曲线

```mermaid
xychart-beta
    title "sinabs/spring-agent-scope 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-16", "2026-12-24"]
    y-axis "stars" 98 --> 103
    line [99, 100, 101, 102, 102]
```

2026-11-25 99 → 2026-12-24 102（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `0a7778e6735d` · [字段定义](../../DATASET.md)*
