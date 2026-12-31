# JudgmentLabs/judgeval

⭐ 1,073 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/JudgmentLabs/judgeval) · [官网](https://judgmentlabs.ai/) · 组织维护

**Agent 改进的 Python SDK：追踪与评测 LLM 应用**

Judgeval 是面向 agent 改进的开源 Python SDK，提供基于 OpenTelemetry 的追踪（@Tracer.observe() 装饰器自动捕获输入、输出与 token 用量）与 prompt-based 的 agent judge 评测：judge 对 trace 打标签并累积为可检索记录，可在生产流量上在线打分或回放历史 trace 验证修复。提供 CLI 管理 agent、trace、judge 与评测，支持 MCP 服务器插桩与只读 SQL 查询虚拟 schema。使用需配置 JUDGMENT_API_KEY 与 ORG_ID，由 Judgment Labs 维护。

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

- 基于 OpenTelemetry 的函数级追踪，自动捕获输入/输出/token 用量
- prompt-based agent judge 对 trace 打标签并支持在线监控与 Slack 告警
- MCP 服务器插桩：工具调用转为标准 trace，工具内部捕获为子 span
- CLI 与 MCP Server 接口：查询 trace、部署 judge、运行评测

## 适用场景

- 检测生产环境 agent 的失败并定位根因
- 上线前用历史 trace 回放验证修复效果
- 在 IDE 或 AI 助手中直接查询 agent trace 与失败
- 对 MCP 服务器做工具调用追踪与对话分组

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L19: Judgeval is an open-source Python SDK for agent improvement. It provides tracing and Agent judge evaluation for LLM
> L25: **OpenTelemetry-based tracing** -- Instrument any function with `@Tracer.observe()`. Automatically captures inputs,
> L31: **Broad integrations** -- Auto-instrumentation for OpenAI, Anthropic, Google GenAI, and Together AI. Framework supp

## 星数曲线

```mermaid
xychart-beta
    title "JudgmentLabs/judgeval 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1070 --> 1075
    line [1073, 1074, 1073, 1074, 1073, 1072, 1071, 1072, 1073, 1072, 1073, 1073]
```

2026-12-02 1,073 → 2026-12-31 1,073（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `95f0296408c2` · [字段定义](../../DATASET.md)*
