# mishrasanjeev/grantex

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/mishrasanjeev/grantex) · [官网](https://grantex.dev) · 组织维护

**给 AI 代理提供身份、授权与审计的委托授权协议**

Grantex 是面向 AI 代理的委托授权协议及参考实现：为每个代理提供可验证身份、来自人或组织的作用域限定、限时且可撤销的权限，支持多代理委托、服务端验证与审计记录。提供 Apache 2.0 开源 SDK（TypeScript/Python/Go）与 source-available 服务器；组织使用平台需签署商业协议。定位与 OAuth 2.0、MCP 互补，另含代理预付费钱包、x402 v2 支付与 OACP 授权层。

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

- 基于 IETF 草案 OAuth Agent Grants 的委托授权协议（PAR/PKCE/DPoP/撤销）
- 开源 SDK：npm/PyPI 发布的 TypeScript、Python 与 Go 客户端（Apache 2.0）
- 代理预付费钱包：预算组、人工审批、原子预留、停止控制
- OACP 签名工件与 ES256 验证的代理商务授权层

## 适用场景

- AI 代理代表用户执行操作时让服务端核验其权限范围
- 合规场景下保留代理行为的不可篡改审计记录
- 为代理发放受策略管控的预付费钱包与支付授权
- 多级代理委托中的权限衰减与撤销管理

## 场景标签

 · 领域:AI 代理基础设施/安全与授权

## 证据(README 行号)

> L57: Grantex is a delegated authorization protocol and reference implementation for AI agents, with open-source SDKs and
> L59: Grantex complements OAuth 2.0 and MCP: OAuth handles application and user authorization, MCP connects models to too
> L16: ### AI Agent Authorization and Delegated Access, with Open-Source SDKs

## 星数曲线

```mermaid
xychart-beta
    title "mishrasanjeev/grantex 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-03 34 → 2027-01-01 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `427e3f859f44` · [字段定义](../../DATASET.md)*
