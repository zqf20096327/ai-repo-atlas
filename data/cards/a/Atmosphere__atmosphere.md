# Atmosphere/atmosphere

⭐ 3,847 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Atmosphere/atmosphere) · [官网](https://async-io.live) · 组织维护

**JVM 上 AI agent 的实时运行时框架：统一 SPI 接入多框架**

面向 JVM 团队的 agent 运行时框架：一个 @Agent 类经 AgentRuntime SPI 分发到 12 个运行时适配器（Spring AI、LangChain4j、Anthropic、Cohere 等），通过 WebSocket、SSE、gRPC 等传输向浏览器端流式输出，并经 MCP、A2A、AG-UI 协议对外暴露。内置治理机制：策略准入、人工审批、成本上限、PII 改写、会话检查点与血缘记录。范围声明为事件驱动框架，不含模型托管与调度，由用户所选容器负责计算。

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

- 12 个运行时适配器经契约测试钉定能力矩阵
- 深度 agent 默认套件：记忆、计划、虚拟文件系统、子 agent 委派
- 持久化 HITL 审批与可重连的 durable session
- 浏览器端 SDK（atmosphere.js）与 Slack/Telegram/Discord 等渠道模块

## 适用场景

- 在既有 Spring Boot/Quarkus 栈内为 agent 加装实时流式与治理层
- 同一份 @Agent 代码按需切换 Spring AI/LangChain4j 等运行时
- 为 agent 接入 MCP、A2A、AG-UI 及多聊天渠道暴露
- 需要人工审批与成本上限的多租户 agent 生产部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Atmosphere is built for teams that need AI agents to behave like production services: streaming over real transport
> L35: |Runtime dispatch|`atmosphere-ai` `AgentRuntime` SPI + 12 adapters with contract-tested capability flags|Model host
> L130: `atmosphere-ai` ships the `AgentRuntime` SPI plus the Built-in OpenAI-compatible adapter. Eleven additional adapte

## 星数曲线

```mermaid
xychart-beta
    title "Atmosphere/atmosphere 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3842 --> 3848
    line [3844, 3843, 3844, 3843, 3844, 3845, 3846, 3847, 3847]
```

2026-12-03 3,844 → 2027-01-01 3,847（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `690c6c20784e` · [字段定义](../../DATASET.md)*
