# mishrasanjeev/grantex

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/mishrasanjeev/grantex) · [官网](https://grantex.dev) · 组织维护

**为 AI Agent 提供身份、授权与审计的协议与 SDK/云服务**

Grantex 是面向 AI Agent 的委托授权协议及参考实现：为每个 Agent 提供可验证身份，以及来自个人或组织的有范围、限时、可撤销的授权，支持多级 Agent 委托、服务端验证与审计记录。定位为 OAuth 2.0 与 MCP 的互补层，用于 Agent 代替人执行操作时服务方核验其权限。提供 TypeScript/Python/Go SDK（Apache 2.0 开源）与 source-available 服务器，含 Agent 预付费钱包、x402 v2 支付集成与 OACP 签名工件。组织使用需签署商业协议。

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

- OAuth Agent Grants Profile：PAR、PKCE S256、DPoP、RFC 9207/8693/7009 实现
- Agent 预付费钱包：预算组、精确人工审批、原子预留、停止控制
- x402 v2 支付消息与 Base 原生 USDC EIP-3009 支付路径
- 多语言 SDK（TypeScript/Python/Go）与 MCP 工具服务器

## 适用场景

- Agent 代替用户调用第三方服务时，服务端核验该 Agent 的权限范围
- 企业为 Agent 交易行为配置预算、审批与撤销等治理控制
- 合规场景下生成不可篡改的授权审计记录（DPDP/EU AI Act 映射）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L57: Grantex is a delegated authorization protocol and reference implementation for AI agents, with open-source SDKs and
> L59: Grantex complements OAuth 2.0 and MCP: OAuth handles application and user authorization, MCP connects models to too
> L16: ### AI Agent Authorization and Delegated Access, with Open-Source SDKs

## 星数曲线

```mermaid
xychart-beta
    title "mishrasanjeev/grantex 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-22 34 → 2026-12-21 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `796682264fee` · [字段定义](../../DATASET.md)*
