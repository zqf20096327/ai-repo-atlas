# Atmosphere/atmosphere

⭐ 3,846 · Java · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Atmosphere/atmosphere) · [官网](https://async-io.live) · 组织维护

**JVM 上的 AI Agent 实时运行时框架：统一传输、治理与多适配器**

面向 JVM 的实时事件驱动 AI agent 框架：一个 @Agent 注解声明的 agent 通过统一广播管线在 WebSocket、SSE、长轮询、gRPC（可选 WebTransport/HTTP3）上流式输出，并提供策略准入、@AgentScope、人工审批（HITL）、成本上限、PII 改写、管理端 kill switch 等治理机制。通过 AgentRuntime SPI 提供 12 个运行时适配器（Spring AI、LangChain4j、Anthropic、Cohere、Google ADK、Koog 等），同一 agent 代码可切换适配器；以 MCP、A2A、AG-UI 协议及 Slack/Telegram/Discord 等渠道模块暴露。明确不托管模型权重，宿主容器负责计算与调度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- @Agent 注解默认携带完整 deep-agent 能力：记忆、write_todos 计划、虚拟文件系统、子 agent 委托
- AgentRuntime SPI 12 个适配器，能力由契约测试钉定
- 持久化 HITL 审批、可恢复会话、默认开启的 lineage 观测
- MCP、A2A、AG-UI 协议端点与 Slack/Telegram/Discord/WhatsApp/Messenger 渠道适配

## 适用场景

- 在既有 JVM/Spring Boot 技术栈中接入受治理的多渠道 AI agent
- 为 agent 对接 MCP/A2A/AG-UI 客户端与消息渠道
- 需要人工审批与可恢复长任务的生产级 agent 工作流

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The real-time engine for AI agents on the JVM. Tokens flow from the LLM runtime to the client through a broadcaster
> L35: |Runtime dispatch|`atmosphere-ai` `AgentRuntime` SPI + 12 adapters with contract-tested capability flags|Model host
> L130: `atmosphere-ai` ships the `AgentRuntime` SPI plus the Built-in OpenAI-compatible adapter. Eleven additional adapte

## 星数曲线

```mermaid
xychart-beta
    title "Atmosphere/atmosphere 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-24", "2026-12-25", "2026-12-30"]
    y-axis "stars" 3841 --> 3847
    line [3842, 3843, 3844, 3843, 3844, 3843, 3844, 3845, 3846, 3846]
```

2026-12-01 3,842 → 2026-12-30 3,846（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `cd64d20bd4b2` · [字段定义](../../DATASET.md)*
