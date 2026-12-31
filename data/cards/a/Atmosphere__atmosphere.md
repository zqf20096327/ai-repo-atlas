# Atmosphere/atmosphere

⭐ 3,847 · Java · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Atmosphere/atmosphere) · [官网](https://async-io.live) · 组织维护

**JVM 上的 AI agent 实时运行时框架：一份 @Agent 代码多框架/多通道分发**

面向 JVM 团队的事件驱动 agent 框架：通过 @Agent 注解声明 agent，经 AgentRuntime SPI 接入 Spring AI、LangChain4j、Google ADK、Koog、Anthropic 等 12 个运行时适配器，并以 WebSocket/SSE/gRPC/长轮询向浏览器、MCP、A2A、AG-UI 及 Slack/Telegram 等通道流式输出。内置内存与计划工具、虚拟文件系统、子 agent 委托、策略准入、人工审批、成本上限与 lineage 观测。宿主容器（Tomcat/Quarkus/Spring Boot 等）负责计算与调度；支付与商业原语不在范围内。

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

- 一个 AgentRuntime SPI 带 12 个运行时适配器，能力由契约测试固定
- WebSocket/SSE/gRPC/长轮询统一的 broadcaster 流式管道，WebTransport/HTTP3 可选
- MCP、A2A、AG-UI 端点及 Slack/Telegram/Discord/WhatsApp/Messenger 通道适配
- 策略准入、@AgentScope、持久化 HITL 审批、成本上限与 admin kill switch

## 适用场景

- 在既有 Spring Boot/Quarkus 栈中为 agent 增加流式传输与治理
- 同一 agent 代码在多个 AI 框架适配器间切换而不重写端点
- 为 agent 提供人工审批与成本/PII 等执行管控
- 把 agent 通过 MCP/A2A/AG-UI 及即时通讯渠道对外暴露

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The real-time engine for AI agents on the JVM. Tokens flow from the LLM runtime to the client through a broadcaster
> L20: |Swap AI integrations|One `AgentRuntime` SPI with twelve runtime adapters and contract-tested capability flags|
> L130: `atmosphere-ai` ships the `AgentRuntime` SPI plus the Built-in OpenAI-compatible adapter. Eleven additional adapte

## 星数曲线

```mermaid
xychart-beta
    title "Atmosphere/atmosphere 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 3842 --> 3848
    line [3843, 3844, 3843, 3844, 3843, 3844, 3845, 3846, 3847]
```

2026-12-02 3,843 → 2026-12-31 3,847（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d47cde1aa790` · [字段定义](../../DATASET.md)*
