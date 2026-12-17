# traccia-ai/traccia-py

⭐ 568 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/traccia-ai/traccia-py) · [官网](https://traccia.ai/) · 组织维护

**给 AI Agent 团队提供追踪、评测与运行时治理的 OpenTelemetry SDK**

基于 OpenTelemetry 的 Python SDK，定位为 AI agent 控制平面：init() 自动追踪 OpenAI/Anthropic/Gemini/Groq 调用并记录 token 与成本，trace 可发送到任意 OTLP 后端（Jaeger/Grafana 等）或 Traccia 平台；evaluate() 在数据集上本地评分 agent 输出并在 CI 中按质量/成本/延迟阈值拦截；提供 prompt 版本注册表与 @govern 装饰器做调用前策略检查（消费上限、循环上限、高风险工具拦截）。无账号可本地追踪与评测；策略、持久化实验与 Gateway 需账号或付费计划。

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

- 自动 patch OpenAI/Anthropic/Gemini/Groq SDK，span 上记录 token 与成本
- @govern 运行时策略：Spend Cap、Loop Cap、Refund Guard、高风险工具拦截，支持 Observe/Warn/Block 三模式
- evaluate() 本地评测与 CI 阈值拦截，支持 LLM judge 评分
- 无法改代码的 agent 可改 base URL 指向 Traccia Gateway

## 适用场景

- 给生产环境中的 LLM 应用接入追踪与成本观测
- 在 CI 中评测 agent 质量并按成本/延迟阈值拦截合并
- 给自主 agent 设置预算与工具调用策略防止失控
- 按 EU AI Act / HIPAA 要求留存运行证据

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **The AI agent control plane. Observe, evaluate, govern and prove what your agents do.**
> L5: An open-source Python SDK for tracing, evaluations, prompt management, and runtime governance, built on OpenTelemetr
> L15: - **Observe.** `init()` traces every OpenAI, Anthropic, Gemini and Groq call, with tokens and cost on each span. Se

## 星数曲线

```mermaid
xychart-beta
    title "traccia-ai/traccia-py 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-27", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 90 --> 618
    line [134, 136, 146, 148, 450, 525, 559, 568, 574, 567, 567]
```

2026-11-18 134 → 2026-12-17 567（+433）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b6bfe0bea9f4` · [字段定义](../../DATASET.md)*
