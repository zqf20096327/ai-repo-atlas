# traccia-ai/traccia-py

⭐ 576 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/traccia-ai/traccia-py) · [官网](https://traccia.ai/) · 组织维护

**给 AI Agent 提供 tracing、评估与运行时策略管控的 Python SDK**

基于 OpenTelemetry 的 Python SDK，提供四类能力：tracing（记录 OpenAI/Anthropic/Gemini/Groq 调用的 token 与成本）、评估（在数据集上打分并在 CI 中按质量/成本/延迟阈值判定）、prompt 版本管理、运行时治理（在 LLM 与工具调用前执行策略检查，如支出上限、循环上限、高风险工具拦截）。多数功能无需注册账户即可本地运行；策略执行、prompt 注册表等需账户。另提供 Gateway 模式覆盖无法修改代码的 agent。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动 patch OpenAI/Anthropic/Gemini/Groq SDK 并在 span 上记录 token 与成本
- @govern 在调用前执行策略：Spend Cap、Loop Cap、Refund Guard、High-Risk Tool 等
- evaluate() 本地评估 agent，可在 CI 中按质量/成本/延迟阈值阻断
- Gateway 模式通过改 base URL 接管不可修改代码的 agent 调用

## 适用场景

- 拦截超支、死循环或调用危险工具的 agent
- 在 CI 中对 agent 质量与成本做回归检查
- 为 EU AI Act / HIPAA 留存 agent 运行证据
- 通过 OTLP 导出 trace 到 Jaeger/Grafana 等现有后端

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **The AI agent control plane. Observe, evaluate, govern and prove what your agents do.**
> L5: An open-source Python SDK for tracing, evaluations, prompt management, and runtime governance, built on OpenTelemetr
> L17: - **Govern.** Check each LLM and tool call before it runs: stop an agent that overspends, loops or calls the wrong 

## 星数曲线

```mermaid
xychart-beta
    title "traccia-ai/traccia-py 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 93 --> 617
    line [136, 146, 148, 450, 525, 559, 568, 574, 567, 568, 567, 568, 570, 573, 574, 574]
```

2026-12-04 136 → 2027-01-02 574（+438）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `19eb9302952f` · [字段定义](../../DATASET.md)*
