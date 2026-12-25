# agentcathq/agentcat-typescript-sdk

⭐ 129 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/agentcathq/agentcat-typescript-sdk) · [官网](https://agentcat.com) · 组织维护

**给 MCP server 所有者提供 agent 使用分析的平台 SDK**

AgentCat 是面向 MCP 服务器所有者的分析平台，通过一行代码在 MCP 服务器内注入轻量中间件：为每个工具调用注入 session_id/agent_id/context 等参数以采集用户意图与行为模式，支持会话回放与 trace 调试，并将遥测（日志/trace/错误）转发到 OpenTelemetry、Datadog、Sentry、PostHog 等。提供用户识别钩子、敏感数据脱敏（自动遮蔽 authorization/cookie 等键）与可关闭的内部诊断；v2 适配 MCP 无状态协议更新。前名 MCPcat（npm 包 mcpcat）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- track() 中间件注入 session_id/agent_id/context 采集 agent 意图
- 会话回放与 trace 调试，跨部署调试 MCP 会话
- 遥测一键转发到 OpenTelemetry/Datadog/Sentry/PostHog
- 敏感键自动遮蔽，支持自定义 redact 钩子

## 适用场景

- 了解用户 agent 如何使用我的 MCP 工具、缺什么功能
- 排查 LLM 被我的 API 搞混导致 agent 卡住的问题
- 把 MCP 服务器遥测接入现有可观测性平台

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L29: AgentCat is an analytics platform for MCP server owners 🐱. It captures user intentions and behavior patterns to hel
> L53: AgentCat works as a lightweight middleware inside your MCP server. When you call `track()`, it seamlessly modifies 

## 星数曲线

```mermaid
xychart-beta
    title "agentcathq/agentcat-typescript-sdk 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-25"]
    y-axis "stars" 126 --> 130
    line [127, 128, 129, 128, 129, 129]
```

2026-11-26 127 → 2026-12-25 129（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4feeaea90277` · [字段定义](../../DATASET.md)*
