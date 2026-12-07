# zalando-incubator/agentic-identity-broker

⭐ 86 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zalando-incubator/agentic-identity-broker) · [官网](https://agenticidentitybroker.dev) · 组织维护

**为 AI agent 提供委托授权与同意管理的身份代理**

管理 Agentic AI 中 on-behalf-of 流程的委托链，桥接不同 OAuth2 基础设施，并提供安全 token 保管库。通过 Agentgateway 等网关部署在调用路径中，为 agent 与 MCP server 开发者卸载认证负担；用户可为 agent 在 Google、GitHub、Databricks、Linear 等服务上授予细粒度可撤销权限。包含同意管理 UI、结构化 JSON 审计日志、fail-closed 设计；MIT 许可，文档含 Quickstart 与架构说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OAuth2 委托与用户同意管理，支持作用域限制与撤销
- 集中 token exchange 与安全 token vault，经网关在调用路径内执行
- 内置同意管理 UI 与工具调用审批（central authorization prompts）
- 结构化 JSON 审计日志，fail-closed 架构与敏感值脱敏

## 适用场景

- 内部 MCP server 部署时集中处理 OAuth2 仪式与 token 管理
- SaaS 向客户提供 MCP server 时记录 agent 使用与授权审计
- 托管 agent 场景下用一个用户 token 访问多个 MCP server
- 通过特权客户端（如 Slack 桥）发起无用户在线的委托链

## 场景标签

 · 领域:AI 基础设施/身份认证

## 证据(README 行号)

> L27: **Agentic Identity Broker** manages delegation chains for on-behalf-of flows in Agentic AI, bridges distinct OAuth2
> L52: Frameworks like FastMCP can implement the whole OAuth2.1 ceremonies as mandated by the MCP spec but this means that

## 星数曲线

```mermaid
xychart-beta
    title "zalando-incubator/agentic-identity-broker 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 28 --> 91
    line [33, 69, 76, 77, 78, 79, 80, 81, 82, 83, 85, 86, 86]
```

2026-11-07 33 → 2026-12-07 86（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `96abe77ecb28` · [字段定义](../../DATASET.md)*
