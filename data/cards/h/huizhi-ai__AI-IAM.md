# huizhi-ai/AI-IAM

⭐ 796 · Java · MIT · 推送 2026-12-22 · [GitHub](https://github.com/huizhi-ai/AI-IAM) · [官网](https://github.com/huizhi-ai) · 组织维护 · 中文 README

**面向人类与 AI Agent 的多租户身份、RBAC 与网关治理平台**

基于 Java 17 / Spring Boot 3.5 / PostgreSQL / Vue 3 / Apache APISIX 构建的自托管多租户 IAM 平台，为 AI Agent 提供一等身份主体（Agent principal）、audience 隔离（portal/ai/mcp）、sk_live_... 单一 audience 机器密钥、token exchange 下发降权令牌，并内置可审计的 MCP Gateway（Streamable HTTP + SSE）。通过 APISIX forward-auth 做边缘接入；APISIX 可选，核心与 MCP gateway 可独立运行。含钉钉/纷享销客 SSO 连接器，当前版本 v0.2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- AI Agent 一等身份主体与 sk_live_... 机器密钥（SHA-256 哈希存储）
- audience 隔离：portal 令牌在 AI/MCP 网关被拒绝，需显式 token exchange
- 内置 MCP Gateway，按 scope 过滤 tools/list 并审计每次 tools/call
- APISIX forward-auth 零信任边缘接入，钉钉/纷享销客组织同步

## 适用场景

- 为接入 LLM/MCP 工具服务的企业统一管理人类与 Agent 的权限
- 用 token exchange 将人类会话降权为 ai/mcp 范围令牌
- 审计 Agent 对 MCP 工具的每次调用并归因到具体员工
- 中国企业的 SSO 与组织架构同步场景

## 场景标签

 · 领域:企业基础设施/身份与网关治理

## 证据(README 行号)

> L28: **AI-IAM is an OAuth 2.0 (authorization code + PKCE) + multi-tenant isolation auth center built for AI agents.** Ag
> L44: |**MCP Governance**|Application-specific ad-hoc wrappers|Built-in `mcp-gateway` with scope-filtered `tools/list` an
> L143: No. APISIX is the recommended edge for zero-trust `forward-auth`, but the IAM core, token exchange, and MCP gatewa

## 星数曲线

```mermaid
xychart-beta
    title "huizhi-ai/AI-IAM 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 400 --> 973
    line [447, 667, 819, 858, 926, 796]
```

2026-12-18 447 → 2026-12-23 796（+349）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ba440a5eff1b` · [字段定义](../../DATASET.md)*
