# casdoor/casdoor

⭐ 15,037 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/casdoor/casdoor) · [官网](https://casdoor.ai) · 组织维护

**自托管 IAM 认证服务器，含 MCP 网关与 Web UI**

单点登录与身份认证服务器，提供 Web 管理控制台；以同一用户目录支持 OAuth 2.0、OIDC、SAML 2.0、CAS、LDAP、SCIM 2.0、WebAuthn、TOTP/MFA 等协议，并可对接 Google Workspace、Microsoft Entra ID、GitHub 等身份源。授权策略通过 Casbin 表达（ACL/RBAC/ABAC）。AI 相关功能包括 MCP 网关（暴露 Model Context Protocol 服务器并控制访问）与 A2A 代理间通信支持。技术栈为 Go 后端 + React 前端，支持 Docker、Helm 与源码部署，面向需要自持用户目录的开发团队与企业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 100,313 位贡献者
- 涨星:近 1 天 **+11**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 6,622(100 个 release)
- 平台:— · 协议:MCP

## 能力要点

- 同一用户目录支持 OAuth 2.0/OIDC/SAML/CAS/LDAP/SCIM 多协议
- MCP 网关：暴露 Model Context Protocol 服务器并控制访问
- 基于 Casbin 的 ACL/RBAC/ABAC 策略授权与多组织多租户
- 提供 Go/Java/Python/Node.js/.NET 等多语言 SDK 与 REST API

## 适用场景

- 为企业多个新旧应用统一接入单点登录
- 通过 MCP 网关控制 AI agent 对工具服务器的访问
- 对接 Google/GitHub/Entra ID 等外部身份源做社交登录
- 用 Helm 在 Kubernetes 上部署自托管身份服务

## 场景标签

 · 领域:身份与访问管理/安全基础设施

## 证据(README 行号)

> L7:  Casdoor is a single sign-on (SSO) and authentication server with a web console.
> L225: - **MCP gateway** — expose Model Context Protocol servers and control access to them
> L90: Casdoor is a **complete identity provider**, not an authentication proxy and not a library you embed. It stores you

## 星数曲线

```mermaid
xychart-beta
    title "casdoor/casdoor 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 14613 --> 15075
    line [14651, 14782, 14809, 14830, 14843, 14844, 14857, 14861, 14871, 14879, 14894, 14906, 14915, 14920, 14925, 14931, 14954, 14962, 14972, 14977, 14982, 14993, 15012, 15020, 15025, 15034, 15037]
```

2026-11-07 14,651 → 2026-12-07 15,037（+386）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c2c5903c3717` · [字段定义](../../DATASET.md)*
