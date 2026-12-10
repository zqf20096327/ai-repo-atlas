# mnemopay/mnemopay-sdk

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/mnemopay/mnemopay-sdk) · [官网](https://mnemopay.com) · 组织维护

**为执行敏感操作的 AI agent 提供治理与信任层：信用分+审计链**

定位于支付通道（Stripe/Paystack/Lightning/x402/Google AP2）之上、agent 运行时之下的规则与证据层：Charter 使命范围声明、策略执行与人在环审批、FiscalGate 预算管控、300-850 五分量 agent 信用分、Merkle 锚定账本、EWMA 异常检测，并输出符合 EU AI Act Article 12 的审计包。以 npm 包（CommonJS）发布，14 个模块、6 条支付通道、支持子路径导入与 MCP server 计费场景。自述非银行、非资金传输方、非 agent 框架；Charter/FiscalGate/Article 12 目前仅 TypeScript 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 信用分（300-850，五分量加权，对应费率与信任等级）
- MerkleAudit 防篡改审计链与 EU AI Act Article 12 审计包
- FiscalGate 预算管控与人在环审批策略执行
- Sub-second 治理延迟基准与 CI 延迟回归守护

## 适用场景

- 为按调用收费的 MCP server 接入小额计费与信用分风控
- 给执行资金或基础设施变更的 agent 加预算管控与审计留痕
- 多 agent 并行任务共享一份审计链与预算上限
- 受监管管道需在不改 prompt 的前提下记录 Article 12 遥测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **The governance layer for AI agents that take consequential actions.** Charter-driven mission scope, policy enforce
> L7: MnemoPay sits **above** the rail (Stripe, Paystack, Lightning, Stripe MPP, x402, Google AP2) and **below** the agent
> L34: > **What MnemoPay is NOT:** not a bank, not a money transmitter, not a Stripe replacement, not an agent framework, 

## 星数曲线

```mermaid
xychart-beta
    title "mnemopay/mnemopay-sdk 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `6e9a0dedc285` · [字段定义](../../DATASET.md)*
