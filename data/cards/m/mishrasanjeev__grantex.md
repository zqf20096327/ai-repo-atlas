# mishrasanjeev/grantex

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/mishrasanjeev/grantex) · [官网](https://grantex.dev) · 组织维护

**为 AI agent 提供委托授权、身份与审计的基础设施**

Grantex 是面向 AI agent 的委托授权协议与参考实现：为每个 agent 提供可验证身份，从人或组织获得带范围、限时、可撤销的权限，支持多级 agent 委托、服务端验证与不可篡改审计记录。包含 Apache 2.0 开源的 TypeScript/Python/Go SDK 与 source-available 的授权服务。协议层补位 OAuth 2.0 与 MCP：OAuth 管应用与用户授权，MCP 连接模型与工具，Grantex 证明哪个 agent 可代表谁执行什么操作。另含 agent 预付费钱包与 x402 v2 支付能力。组织商用或自托管需签署商业协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 委托授权协议：范围化、限时、可撤销的 agent 权限与加密身份
- 实现 OAuth Agent Grants IETF 草案（PAR、PKCE S256、DPoP、RFC 8693/7009）
- agent 预付费钱包与 x402 v2 支付消息、Base USDC EIP-3009 支付
- 提供 MCP Tool Server 与 DPDP/EU AI Act 合规映射

## 适用场景

- 让 AI agent 代表用户调用第三方服务，服务端可验证其权限范围
- 多 agent 间进行权限委托并保留审计记录
- 为 agent 配置带预算与人工审批的预付费钱包
- 满足 DPDP 或 EU AI Act 的合规映射需求

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L57: Grantex is a delegated authorization protocol and reference implementation for AI agents, with open-source SDKs and
> L59: Grantex complements OAuth 2.0 and MCP: OAuth handles application and user authorization, MCP connects models to too
> L180: ## OAuth Agent Grants Profile

## 星数曲线

```mermaid
xychart-beta
    title "mishrasanjeev/grantex 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-13 34 → 2026-12-12 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4021259f94b9` · [字段定义](../../DATASET.md)*
