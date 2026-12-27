# mishrasanjeev/grantex

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/mishrasanjeev/grantex) · [官网](https://grantex.dev) · 组织维护

**为 AI agent 提供可撤销的委派授权、身份与审计基础设施**

Grantex 是面向 AI agent 的委派授权协议与参考实现：为每个 agent 提供可验证身份，以及来自个人或组织的带范围、限时、可撤销的权限，支持多级 agent 委派、服务端验证与审计记录。采用 OAuth Agent Grants Profile（PAR、PKCE S256、DPoP、RFC 8693/7009），并提供 agent 预付费钱包与 x402 v2 支付流程、OACP 签名工件层。SDK（TS/Python/Go）为 Apache 2.0 开源，服务器源码可见；任何组织使用或自托管平台须签署商业协议，个人使用免费。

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

- agent 获得 scoped、限时、可撤销的委派权限与加密身份，附不可变审计记录
- 实现 IETF 候选草案 OAuth Agent Grants（PAR/PKCE/DPoP/RFC 9207/8693/7009）
- agent 预付费钱包：多级预算控制、原子预留、人工审批与 x402 v2/Base USDC 支付
- 多语言 SDK（TypeScript/Python/Go）Apache 2.0 开源，MCP 工具服务器

## 适用场景

- 让 AI agent 代表用户调用第三方服务并由服务端验证其权限范围
- 多 agent 之间传递并收敛委派权限、生成合规审计记录
- 为 agentic 支付场景设置预算、审批与即时停止控制

## 场景标签

 · 领域:AI agent 安全/授权基础设施

## 证据(README 行号)

> L57: Grantex is a delegated authorization protocol and reference implementation for AI agents, with open-source SDKs and
> L59: Grantex complements OAuth 2.0 and MCP: OAuth handles application and user authorization, MCP connects models to too
> L2: > **Commercial agreement required.** Any organisation must sign a commercial

## 星数曲线

```mermaid
xychart-beta
    title "mishrasanjeev/grantex 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-28 34 → 2026-12-27 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `be964ab0006b` · [字段定义](../../DATASET.md)*
