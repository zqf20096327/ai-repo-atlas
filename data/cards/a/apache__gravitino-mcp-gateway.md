# apache/gravitino-mcp-gateway

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/apache/gravitino-mcp-gateway) · [官网](https://gravitino.apache.org) · 组织维护

**MCP 服务器的安全认证网关：统一登录、访问控制与审计**

Apache Gravitino 项目下的 MCP 网关：用户通过 Okta/Keycloak/Microsoft Entra ID 等 IdP 完成 OAuth 登录，网关为每个 MCP 服务器管理凭据（令牌交换 RFC 8693、短期签名令牌、AES-256-GCM 加密存储），提供 /mcp/<server ID> 的流式 HTTP 代理与按服务器工具过滤，访问需管理员审批或开放，所有调用写入审计日志并输出 Prometheus 指标。含管理 REST API 与 gravitino-mcp CLI（本地代理、客户端配置）。当前为 beta，配置与 API 可能变化；登录 cookie 默认依赖 HTTPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OAuth 单点登录（浏览器与 RFC 8628 设备流），发布 RFC 9728 受保护资源元数据
- 按服务器的多类型凭据管理：令牌交换、短期签名令牌、basic auth，AES-256-GCM 加密存储
- 访问控制（用户申请+管理员审批）与完整审计日志、Prometheus 指标
- gravitino-mcp CLI 本地代理与 GKE/GCE/EKS workload identity 服务账号接入

## 适用场景

- 企业内为多个 MCP 服务器统一接入现有身份提供方
- 控制哪些用户/服务账号可以调用哪些 MCP 服务器
- 记录 MCP 调用日志以满足审计要求

## 场景标签

 · 领域:LLM 基础设施/MCP 网关

## 证据(README 行号)

> L3: The Apache Gravitino MCP Gateway is a secure authentication gateway for MCP (Model
> L30: - **MCP proxy.** Streamable HTTP at `/mcp/<server ID>`, with per-server tool
> L40: - **CLI** (`gravitino-mcp`). Signs in, configures installed AI clients, and runs

## 星数曲线

```mermaid
xychart-beta
    title "apache/gravitino-mcp-gateway 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-07 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `52c7f7068291` · [字段定义](../../DATASET.md)*
