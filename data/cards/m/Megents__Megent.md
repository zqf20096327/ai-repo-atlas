# Megents/Megent

⭐ 109 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/Megents/Megent) · [官网](https://www.megent.dev) · 个人维护

**为 AI Agent 工具调用提供策略拦截的安全中间件**

Magent 是一个开源的 AI Agent 安全中间件，位于 Agent 与工具调用之间，在执行时按 YAML 策略对每次工具调用进行允许/拒绝/修改判定。核心机制包括：默认拒绝的 allow/deny 策略、敏感数据正则脱敏（pii_mask）、JWT（HS256）的 Agent 身份归属、按身份的调用速率限制，以及结构化 JSON 审计日志（可接入 SIEM）。以装饰器或 Runtime 包装两种方式接入，不绑定具体框架。策略包不再随本仓库分发，需通过 policy_repo 路径或环境变量从外部策略仓库加载。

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

- 执行时按 YAML 策略拦截工具调用，默认拒绝（default_action: deny）
- 可配置正则的 PII 参数脱敏
- JWT（HS256）身份归属与按身份速率限制
- 结构化 JSON 审计日志，声明可接入任意 SIEM

## 适用场景

- 为团队 Agent 的工具调用加一层执行时策略管控
- 防止 Agent 参数中泄露 PII 敏感字段
- 对 Agent 调用做身份归属与限流
- 将工具调用决策日志接入安全审计体系

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: Open-source AI agent security middleware for policy-enforced tool calls, prompt injection resistance, and PII maski
> L29: Traditional security tools inspect calls one by one. **Megent enforces policy at execution time.**
> L167: Megent is not a plugin for LangChain, CrewAI, or any other framework. It is an independent security layer.

## 星数曲线

```mermaid
xychart-beta
    title "Megents/Megent 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 93 --> 110
    line [94, 95, 96, 97, 98, 99, 101, 102, 104, 106, 107, 106, 107, 108, 109, 109]
```

2026-12-03 94 → 2026-12-31 109（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8014b17948d2` · [字段定义](../../DATASET.md)*
