# mishrasanjeev/grantex

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/mishrasanjeev/grantex) · [官网](https://grantex.dev) · 组织维护

**AI agent 的身份授权与审计基础设施，为代理行为提供可撤销权限**

Grantex 提供 AI agent 的委托授权协议与参考实现：为每个 agent 建立可验证身份，发放有范围、有时限、可撤销的授权，支持多级委托、服务端验证与不可篡改审计记录，并实现 OAuth Agent Grants IETF 草案、代理预付费钱包与 x402 支付流。SDK（TypeScript/Python/Go）以 Apache 2.0 开源，服务器与平台采用 Personal Use 许可，组织使用需签署商业协议。面向需验证 agent 权限边界的服务提供方与自托管运营者。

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

- OAuth Agent Grants Profile：PAR、PKCE S256、DPoP、RFC 9207/8693/7009
- 代理预付费钱包：多级预算控制、原子预留、人工审批、停用开关
- 多语言 SDK（TypeScript/Python/Go）与 MCP Tool Server
- OACP 权限层：签发并验证 ES256 签名的工件与授权委托

## 适用场景

- 让 AI agent 代替用户执行操作时，服务端精确验证其权限范围
- 为 agent 发放带预算与商家限制的预付费钱包
- 满足 DPDP、EU AI Act 等合规映射下的 agent 审计要求
- 自托管 auth 服务并管理 agent 身份与授权撤销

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
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-21 34 → 2026-12-20 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `39e9bfb2dc95` · [字段定义](../../DATASET.md)*
