# thoughtbot/opentelemetry-instrumentation-ruby_llm

⭐ 55 · Ruby · MIT · 推送 2026-12-04 · [GitHub](https://github.com/thoughtbot/opentelemetry-instrumentation-ruby_llm) · 组织维护

**为 RubyLLM 提供分布式追踪的 OpenTelemetry 埋点 gem**

thoughtbot 维护的 Ruby gem，为 RubyLLM 应用接入 OpenTelemetry 追踪：将 chat completion、tool 调用、Agent 运行（ruby_llm>=1.12.1）、错误处理与 embeddings 生成为遵循 GenAI 语义约定的 span。支持可选的消息内容捕获（默认关闭，注明 PII 风险）、tool 结果截断长度配置、通过 with_otel_attributes 注入自定义属性与 Langfuse prompt 关联，并对 Rails 下持久化的 acts_as_chat 记录自动填充会话 ID。经 gem 或 bundler 安装，支持 Ruby 3.1–3.4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 chat、tool、agent、embeddings 生成 OpenTelemetry span，遵循 GenAI 语义约定
- 可配置捕获输入/输出消息、系统指令与工具定义，含 PII 警示
- with_otel_attributes 支持自定义 span 属性及回调求值
- acts_as_chat 持久化记录自动携带 gen_ai.conversation.id 实现多轮会话关联

## 适用场景

- 给 Ruby on Rails 的 RubyLLM 应用接入分布式追踪
- 把 LLM 调用链路对接 Langfuse 等观测后端
- 追踪 Agent 的工具循环与多次补全过程

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: OpenTelemetry instrumentation for RubyLLM.
> L197: This gem follows the OpenTelemetry GenAI Semantic Conventions.
> L215: This repo is maintained and funded by thoughtbot, inc.

## 星数曲线

```mermaid
xychart-beta
    title "thoughtbot/opentelemetry-instrumentation-ruby_llm 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-11-10 55 → 2026-12-09 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `46f9a7744aee` · [字段定义](../../DATASET.md)*
