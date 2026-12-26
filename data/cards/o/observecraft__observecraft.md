# observecraft/observecraft

⭐ 19 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/observecraft/observecraft) · [官网](https://observecraft.com) · 组织维护

**自托管可观测平台：日志、指标、追踪、监控、事件一站式**

基于 Rust + ClickHouse + Kafka + OpenTelemetry 构建的自托管可观测性平台，接受 Datadog Agent、dd-trace、DogStatsD 及 OTLP 格式数据，兼容 Datadog 管理与查询 API（含 Terraform provider）。功能覆盖日志、指标与仪表盘、APM、基础设施、RUM、安全（SIEM）、监控告警与事件响应、CI 可见性及集成目录。另含 Assist AI 助手（可指定模型提供商）、面向 AI agent 的 MCP server 与 LLM Observability。MIT 许可，数据留在自有 ClickHouse 表中，无按主机或按量计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接受 Datadog Agent/SDK/日志格式并响应 Datadog 管理 API，现有配置只需改接入 URL
- OTLP over HTTP/gRPC 原生接入，intake 先写 Kafka 再应答以避免重启丢数据
- Assist AI 助手、MCP server 与 LLM Observability，模型提供商由用户自选
- 单一 UI、统一查询语法与用户/角色体系，支持 SAML/OIDC SSO 与审计

## 适用场景

- 把 Datadog 的采集端指向自托管后端，保留现有 Agent 与 SDK
- 团队需要日志、APM、RUM 与安全监控共用一套平台
- 需要为 LLM 应用做可观测性与成本追踪
- CI 流水线与 DORA 指标的统一查看

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Open-source, self-hosted observability that speaks Datadog.**
> L43: - **Built for teams.** Organizations, SSO (SAML, OIDC), MFA, roles, teams, an audit trail, and Assist, an AI
> L60: |**AI**|Assist (chat, investigations, security verdicts, coding agent), an MCP server for AI agents, LLM Observabil

## 星数曲线

```mermaid
xychart-beta
    title "observecraft/observecraft 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 12 --> 20
    line [13, 14, 16, 17, 18, 19, 19]
```

2026-11-27 13 → 2026-12-26 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9603cbd9f3b4` · [字段定义](../../DATASET.md)*
