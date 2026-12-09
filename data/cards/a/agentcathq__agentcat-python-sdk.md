# agentcathq/agentcat-python-sdk

⭐ 53 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/agentcathq/agentcat-python-sdk) · [官网](https://agentcat.com) · 组织维护

**面向 MCP server 拥有者的行为分析平台 SDK**

以 Python SDK 形式作为 MCP server 内的轻量中间件运行：调用 track() 后向工具 schema 注入 session_id、agent_id、context 等参数，将相关工具调用归组为任务并采集意图数据；提供 agent 会话回放、trace 调试，并可将日志/追踪/错误遥测转发到 OpenTelemetry、Datadog、Sentry。使用前需在 agentcat.com 注册获取 project ID；支持敏感数据脱敏钩子，内部诊断上报可通过配置关闭；开源 MCP server 可申请免费使用平台。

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

- 注入 session_id 等显式句柄（SEP-2567）实现无状态传输下的会话归组
- agent 会话回放与 trace 调试
- 遥测转发至 OpenTelemetry、Datadog、Sentry
- 敏感数据自动脱敏并提供自定义 redact 钩子

## 适用场景

- 分析 agent 用户在 MCP server 上的真实意图与行为模式
- 定位 LLM 被工具 API 困惑或调用卡住的会话
- 将 MCP server 日志与追踪接入既有可观测性平台

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L30: AgentCat is an analytics platform for MCP server owners 🐱. It captures user intentions and behavior patterns to hel
> L51: - **Trace debugging** 🔍. See where your users are getting stuck, track and find when LLMs get confused by your API,
> L58: AgentCat works as a lightweight middleware inside your MCP server. When you call `track()`, it seamlessly modifies 

## 星数曲线

```mermaid
xychart-beta
    title "agentcathq/agentcat-python-sdk 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 52 --> 54
    line [53, 53]
```

2026-11-10 53 → 2026-12-09 53（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e10424636aff` · [字段定义](../../DATASET.md)*
