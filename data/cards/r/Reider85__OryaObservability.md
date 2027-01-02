# Reider85/OryaObservability

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/Reider85/OryaObservability) · 个人维护

**为 LLM Agent 提供追踪与成本可观测的 SDK**

`agent_obs` 是面向 ReAct 循环、工具调用及 LangGraph/AutoGen/CrewAI 类 Agent 的 Python 3.11+ 异步可观测 SDK。通过 `@agent_observed` 与 `llm_call()`/`tool_call()` 记录 6 类 span，经 OpenTelemetry 导出到 Langfuse 与 ClickHouse，并覆盖 token 成本、PII 防护、评估、漂移、分层存储、SLO 与 RBAC。完整部署涉及 ClickHouse、Postgres、Vault 等后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 6 类 span 与 ULID 风格 ID，经 OpenTelemetry 导出到 Langfuse + ClickHouse
- token 与 USD 成本写入 llm.call span，支持 price_book 有效期与缓存 token 定价
- 正则 PII 检测、字段脱敏、Vault 恢复与 DeBERTa-v3 prompt-injection 分类
- 规则、LLM-as-judge 与 embedding 三类评估器，支持按 trace_id 追加标注与回归告警

## 适用场景

- 我想查看 Agent 循环、LLM 调用和工具调用的完整 trace
- 我要按租户统计 token 成本并执行预算限制
- 我想监控 Agent 回答质量、漂移和 SLO
- 我需要在 Agent 日志中脱敏 PII 并保留审计记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L15: > **OryaObservability** (package `agent_obs`) is a Python 3.11+ async observability SDK for LLM agents — ReAct loop
> L23: LLM agents are hard to operate blind. Traditional APM was built for request/response services, not for multi-step a

## 星数曲线

```mermaid
xychart-beta
    title "Reider85/OryaObservability 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 11 --> 20
    line [12, 18, 19, 19]
```

2026-12-23 12 → 2027-01-02 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6d518002d12a` · [字段定义](../../DATASET.md)*
