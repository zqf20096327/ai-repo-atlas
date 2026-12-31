# traccia-ai/traccia-py

⭐ 573 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/traccia-ai/traccia-py) · [官网](https://traccia.ai/) · 组织维护

**给 AI Agent 提供 OpenTelemetry 追踪、评估与运行时治理的 Python SDK**

基于 OpenTelemetry 的开源 Python SDK，定位为 AI Agent 的控制平面。通过 init()/observe() 自动 patch OpenAI、Anthropic、Gemini、Groq 模型 SDK，记录每次调用的 token 与成本到 span；本地或云端运行 evaluate() 数据集评分，可在 CI 中按质量/成本/延迟阈值失败构建；提供 prompt 注册表做版本管理；@govern 装饰器在调用前执行策略检查（消费上限、循环上限、工具封锁、退款守卫等），需 Traccia 账号。不可改动代码的 agent 可改用 Gateway 方式。Apache 2.0 许可，pip 安装。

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

- 自动 patch OpenAI/Anthropic/Gemini/Groq SDK，span 记录 token 与成本
- @govern 在调用前执行 Spend Cap、Loop Cap、High-Risk Tool 等策略并支持 Block/Warn/Observe 模式
- evaluate() 本地评分，CI 中按质量/成本/延迟门槛失败任务
- 支持导出追踪到任意 OTLP 后端（Jaeger、Grafana Tempo、Zipkin、SigNoz）

## 适用场景

- 为多 Agent 系统追踪每次 LLM 与工具调用的成本和耗时
- 在 CI 中当 Agent 回答质量或成本超阈值时阻断合并
- 限制 Agent 的消费预算、循环次数并拦截高风险工具调用
- 为 EU AI Act / HIPAA 合规留存运行证据

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: An open-source Python SDK for tracing, evaluations, prompt management, and runtime governance, built on OpenTelemetr
> L17: - **Govern.** Check each LLM and tool call before it runs: stop an agent that overspends, loops or calls the wrong 
> L143: ## Works with

## 星数曲线

```mermaid
xychart-beta
    title "traccia-ai/traccia-py 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 93 --> 617
    line [136, 146, 148, 450, 525, 559, 568, 574, 567, 568, 567, 568, 570, 573, 573]
```

2026-12-02 136 → 2026-12-31 573（+437）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `db9c1918389f` · [字段定义](../../DATASET.md)*
