# MHKhan50/agent-tool-permission-gateway

⭐ 9 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/MHKhan50/agent-tool-permission-gateway) · 个人维护

**为 AI agent 工具调用提供规则化权限网关与审计**

位于 AI agent 与其工具之间的运行时网关（toolgate）：每次工具调用须经其检查，机制包括带过期与可收窄委托的能力授权、参数须匹配部署侧可信值的参数规则、速率限制、对外/破坏性操作的人工审批（批准后重新校验），以及 SHA-256 哈希链审计日志。仅依赖 Python 标准库（matplotlib 用于图表），决策为确定性执行。README 给出 11 类攻击家族的一致性测试与 AgentDojo v1.2 重放评测，并列出局限：单进程内存账本、无真实语言模型参与、人工审批者为模拟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 能力授权支持过期、收窄委托与链上全部 agent 持有校验
- 对外/破坏性操作人工审批，批准时重新校验授权
- SHA-256 哈希链审计日志，支持外部锚定头哈希
- 基于 AgentDojo v1.2 的 609 组注入攻击重放评测

## 适用场景

- 为执行工具调用的 agent 系统加一层权限与审批检查
- 对 agent 注入攻击做一致性测试与重放评估
- 以哈希链审计日志追踪每次工具调用决策

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: repository is the working component: a small gateway (`toolgate`) that every tool call from an agent must pass
> L127: - Single process and in-memory ledger. A deployment needs persistent, concurrent storage and an external audit

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/agent-tool-permission-gateway 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `07e937241c81` · [字段定义](../../DATASET.md)*
