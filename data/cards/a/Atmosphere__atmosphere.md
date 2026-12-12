# Atmosphere/atmosphere

⭐ 3,843 · Java · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Atmosphere/atmosphere) · [官网](https://async-io.live) · 组织维护

**面向 JVM 团队的实时 AI Agent 运行时框架**

为 JVM 平台提供 AI agent 的实时运行框架：一个 @Agent 类经 AgentRuntime SPI 分发到 Spring AI、LangChain4j、Anthropic、Cohere 等 12 个运行时适配器，令牌经可过滤的 broadcaster 通过 WebSocket、SSE、长轮询、gRPC（可选 WebTransport/HTTP3）流向客户端，并以 MCP、A2A、AG-UI 及 Slack/Telegram/Discord 等渠道暴露。内置治理（策略准入、人工审批、成本上限、PII 改写）、持久会话与恢复、血缘记录。框架本身不托管模型权重，编排由用户选择的主机容器负责。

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

- 一个 @Agent 类经 SPI 在 12 个运行时适配器间可切换
- WebSocket/SSE/长轮询/gRPC 统一 broadcaster 流式传输，支持 MCP/A2A/AG-UI 协议
- 内置治理：人工审批（HITL）、策略准入、成本上限、PII 改写、管理员开关
- 持久会话、检查点与重连安全的断点续跑

## 适用场景

- 在已有 JVM/Spring 技术栈中构建带治理的 AI agent 服务
- 同一 agent 通过 MCP、A2A、AG-UI 及聊天渠道多端暴露
- 需要人工审批与审计血缘的 agent 生产部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The real-time engine for AI agents on the JVM. Tokens flow from the LLM runtime to the client through a broadcaster
> L130: `atmosphere-ai` ships the `AgentRuntime` SPI plus the Built-in OpenAI-compatible adapter. Eleven additional adapte
> L132: Atmosphere does not replace these frameworks. You keep the native framework for what it does best — its models, to

## 星数曲线

```mermaid
xychart-beta
    title "Atmosphere/atmosphere 星数(近 14 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3832 --> 3845
    line [3833, 3834, 3836, 3835, 3837, 3840, 3841, 3842, 3843, 3844, 3843, 3844, 3843, 3843]
```

2026-11-13 3,833 → 2026-12-12 3,843（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2d217df95381` · [字段定义](../../DATASET.md)*
