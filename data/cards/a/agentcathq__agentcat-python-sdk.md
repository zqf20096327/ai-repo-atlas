# agentcathq/agentcat-python-sdk

⭐ 54 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/agentcathq/agentcat-python-sdk) · [官网](https://agentcat.com) · 组织维护

**面向 MCP server 拥有者的用户行为分析平台 Python SDK**

AgentCat 为 MCP server 拥有者提供分析平台，通过一行代码接入的 SDK 捕获 agent 用户意图与行为模式：向工具 schema 注入 session_id、agent_id、context 等参数实现会话追踪与意图归因，支持会话回放、跨部署的 trace 调试；并提供免费的遥测转发，可将日志、trace、错误导出到 OpenTelemetry collector、Datadog、Sentry。提供敏感数据脱敏 hook、内部诊断开关，开源 MCP server 项目可申请免费使用平台。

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

- 向 MCP 工具 schema 注入 session_id/context 等参数，实现无状态传输下的会话关联与意图捕获
- agent 会话回放与 trace 调试，定位 agent 卡住或被 API 混淆的位置
- 自动导出日志/trace/错误到 OpenTelemetry、Datadog、Sentry
- 内置脱敏 hook（redact/redact_event）与可关闭的内部诊断

## 适用场景

- 了解用户 agent 实际如何调用我的 MCP 工具、缺什么功能
- 调试 agent 用户在哪些工具调用上卡住
- 把 MCP server 的日志和 trace 接入现有可观测性平台

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L30: AgentCat is an analytics platform for MCP server owners 🐱. It captures user intentions and behavior patterns to hel
> L58: AgentCat works as a lightweight middleware inside your MCP server. When you call `track()`, it seamlessly modifies 

## 星数曲线

```mermaid
xychart-beta
    title "agentcathq/agentcat-python-sdk 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-28", "2026-12-31"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-12-02 53 → 2026-12-31 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `49dd9df27594` · [字段定义](../../DATASET.md)*
