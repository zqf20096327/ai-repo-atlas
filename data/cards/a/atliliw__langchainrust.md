# atliliw/langchainrust

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/atliliw/langchainrust) · [官网](https://atliliw.github.io/langchainrust/) · 个人维护 · 中文 README

**Rust 开发者的 agent 框架：带崩溃安全工具执行**

由 25 个 crate 组成的纯 Rust workspace，单一公共门面提供 agents、RAG/BM25/混合检索、LangGraph、MCP、A2A、guardrails 与评估。核心机制是崩溃安全的工具执行：操作状态以 Prepared→InFlight→Succeeded/Failed/Unknown 持久化，未确认结果不自动重试，由操作者显式 resolve；0.35.0 将整个 run 做成可重放/分叉/对比的持久对象。默认构建不含数据库依赖，多主机后端需自行实现 trait。面向需要调用有副作用真实工具的 Rust 服务。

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

- 崩溃安全工具执行：操作 id 稳定、写前持久化、Unknown 不自动重试
- 持久 run：RunHandle 支持从事件重放、分叉与差异对比
- 20+ chat provider 接入，包括 OpenAI、Anthropic、Gemini、DeepSeek、Qwen、Ollama、Bedrock
- AgentTask/AgentTaskRunner 评估轨迹：预期工具调用、参数与来源断言

## 适用场景

- Rust 服务调用有副作用的工具并需要崩溃恢复与审计
- 用单一依赖获得 agents、RAG、MCP/A2A 与评估能力
- 对 agent 运行轨迹做回归测试与版本可比的评估

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Production-grade Rust agents with crash-safe tool execution.**
> L11: A 25-crate pure-Rust workspace with one public facade: agents, tools, RAG / BM25 / hybrid
> L156: |**Protocols**|MCP (stdio, Streamable HTTP, stateless HTTP, OAuth 2.1), A2A v1.0.1 (SSE/WebSocket, push, replay), 

## 星数曲线

```mermaid
xychart-beta
    title "atliliw/langchainrust 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-09", "2026-12-17", "2026-12-19"]
    y-axis "stars" 20 --> 28
    line [21, 22, 23, 24, 25, 27, 27]
```

2026-11-20 21 → 2026-12-19 27（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1dee38f301e4` · [字段定义](../../DATASET.md)*
