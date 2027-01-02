# huizhi-ai/AI-IAM

⭐ 1,208 · Java · MIT · 推送 2026-12-30 · [GitHub](https://github.com/huizhi-ai/AI-IAM) · [官网](https://github.com/huizhi-ai) · 组织维护 · 中文 README

**面向人与 AI Agent 的企业身份、RBAC 与网关治理平台**

自托管、多租户的 IAM 平台，基于 Java 17/Spring Boot 3.5/PostgreSQL/Vue 3 构建，核心解决 AI Agent 场景下的身份问题：通过 audience 隔离（portal/ai/mcp）、Token Exchange 接口、单受众 sk_live_ 密钥（SHA-256 哈希存储）区分人类会话与 Agent 凭证，附带可审计的 MCP Gateway（支持 Streamable HTTP 与 SSE 两种传输）与 APISIX forward-auth 集成。提供钉钉、纷享销客 SSO 连接器与组织同步。当前版本 v0.2.0，README 声明处于快速迭代期。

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

- 一等 Agent 主体：可绑定委托 userId 实现行为归因，maxScopes 上限约束
- Token Exchange 接口将人类 portal 会话换为降权 ai/mcp 令牌，并按实时 RBAC 求交 scope
- 可审计 MCP Gateway：按调用方 scope 过滤 tools/list，记录每次 tools/call
- prod 模式对弱密钥、缺失内部 API key、通配 CORS 采取 fail-closed 启动校验

## 适用场景

- 为企业内的 AI Agent 发放与管理最小权限的机器凭证
- 在 APISIX 边缘做零信任 forward-auth，拒绝跨受众令牌
- 治理 MCP 工具调用并留存审计记录
- 对接钉钉等国内企业 SSO 并同步组织架构

## 场景标签

 · 领域:企业基础设施/身份与权限治理

## 证据(README 行号)

> L32: **AI-IAM is an OAuth 2.0 (authorization code + PKCE) + multi-tenant isolation auth center built for AI agents.** Ag
> L48: |**MCP Governance**|Application-specific ad-hoc wrappers|Built-in `mcp-gateway` with scope-filtered `tools/list` an
> L147: No. APISIX is the recommended edge for zero-trust `forward-auth`, but the IAM core, token exchange, and MCP gatewa

## 星数曲线

```mermaid
xychart-beta
    title "huizhi-ai/AI-IAM 星数(近 15 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 371 --> 1284
    line [447, 667, 819, 858, 926, 796, 843, 920, 1050, 1076, 1147, 1194, 1203, 1208, 1208]
```

2026-12-18 447 → 2027-01-02 1,208（+761）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b5a40cb89623` · [字段定义](../../DATASET.md)*
