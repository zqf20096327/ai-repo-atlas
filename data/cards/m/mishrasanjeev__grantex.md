# mishrasanjeev/grantex

⭐ 34 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/mishrasanjeev/grantex) · [官网](https://grantex.dev) · 组织维护

**给 AI 代理提供授权、身份与审计的协议及 SDK**

Grantex 是面向 AI 代理的委托授权协议与参考实现：为代理提供可验证身份、来自人或组织的有范围、限时、可撤销的权限，支持多级代理委托与服务端验证及审计记录。包含 Apache 2.0 开源 SDK（TypeScript/Python/Go）与 source-available 的认证服务，托管服务商用需签署商业协议。含 OAuth Agent Grants IETF 草案实现、代理预付费钱包、x402 支付与 OACP 授权层。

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

- 为 AI 代理提供范围化、可撤销的委托授权与密码学身份
- SDK 开源（Apache 2.0），实现 OAuth Agent Grants IETF 草案（PAR/PKCE/DPoP）
- 代理预付费钱包：预算控制、精确人工审批、原子预留
- MCP Tool Server 与 x402 v2、Base USDC 支付集成

## 适用场景

- AI 代理代表用户执行操作时，服务端验证代理被允许的具体动作
- 代理商业支付场景下治理钱包支出策略与审批
- 多代理间传递与收窄委托权限并保留审计记录
- 企业满足 DPDP / EU AI Act 合规映射需求

## 场景标签

 · 领域:AI 代理身份与授权基础设施

## 证据(README 行号)

> L16: ### AI Agent Authorization and Delegated Access, with Open-Source SDKs
> L57: Grantex is a delegated authorization protocol and reference implementation for AI agents, with open-source SDKs and
> L59: Grantex complements OAuth 2.0 and MCP: OAuth handles application and user authorization, MCP connects models to too

## 星数曲线

```mermaid
xychart-beta
    title "mishrasanjeev/grantex 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-04 34 → 2027-01-02 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `db058ff2fc48` · [字段定义](../../DATASET.md)*
