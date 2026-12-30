# ijaidev/gojent

⭐ 14 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ijaidev/gojent) · [官网](gojent.com) · 个人维护

**Go 开发者的轻量 AI agent 运行时：流式循环、类型化工具、多模型适配**

为 Go 开发者提供的 AI agent 运行时库：单一流式优先执行循环，工具以 Go 类型定义并由 JSON Schema 生成与校验，另含会话管理、子 agent、结构化输出与上下文压缩等模块。核心模块零第三方依赖，OpenAI/Anthropic/Gemini 适配器、持久化会话存储、MCP 客户端与 OpenTelemetry 遥测均为独立可选模块。要求 Go 1.25.5+，当前处于 v0.x 阶段，次版本可能含破坏性变更。附示例 coding agent 应用 codjent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 核心模块零第三方依赖，四包结构（agent/llm/tool/session）
- 类型化工具：JSON Schema 自动生成并在 handler 前校验
- OpenAI、Anthropic、Gemini 适配器统一于一个 llm.Model 接口
- 内置 MCP 客户端与 OpenTelemetry GenAI 遥测（独立模块）

## 适用场景

- 用 Go 构建带工具调用能力的 LLM agent 应用
- 在无第三方依赖约束的 Go 项目中接入 agent 运行时
- 通过 OpenTelemetry 对 agent 调用链做遥测追踪

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Gojent is a small, strongly typed AI agent runtime for Go (Golang).** One
> L20: - **Small core.** Four packages: `agent`, `llm`, `tool`, and `session`.
> L25: - **Provider neutral.** OpenAI, Anthropic, and Gemini adapters live in separate

## 星数曲线

```mermaid
xychart-beta
    title "ijaidev/gojent 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-30"]
    y-axis "stars" 6 --> 15
    line [7, 10, 12, 14, 14]
```

2026-11-24 7 → 2026-12-30 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7d7da8cc7016` · [字段定义](../../DATASET.md)*
