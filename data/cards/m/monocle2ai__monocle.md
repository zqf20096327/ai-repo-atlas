# monocle2ai/monocle

⭐ 345 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/monocle2ai/monocle) · [官网](http://monocle2ai.org) · 组织维护

**GenAI 应用与 agent 的 OpenTelemetry 追踪与测试框架**

基于 OpenTelemetry 构建的 GenAI 可观测层：通过元模型将 agent 运行、工具调用、LLM 交互、向量检索映射为标准化 span，并为一类框架提供自动插桩适配器，零或少量代码即可输出 OTLP 兼容 trace 到文件、控制台、云存储或 APM 后端。附带 monocle_test_tools 测试包，基于 pytest 对 trace 断言 agent 调用、工具行为、token 成本与错误状态，可纳入 CI/CD。支持 span 内敏感信息脱敏，提供 wrapper 模式免改代码注入追踪。Python/TypeScript 实现。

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

- 基于 OpenTelemetry 的 GenAI 元模型与自动插桩适配器
- monocle_test_tools 基于 pytest 对 trace 断言（agent 调用、工具、token 成本）
- span 导出前默认脱敏（API key/密码/token/内联图像）
- 支持 wrapper/operator 模式免修改代码注入追踪

## 适用场景

- 为 LLM agent 应用生成结构化 trace 并接入现有 OTel 后端
- 在 CI/CD 中对 agent 行为与工具调用做自动化测试
- 多租户 AI 平台按 user_id/tenant_id 过滤与关联 trace
- 追踪 Claude CLI/Codex CLI/Copilot 等 AI 编码助手的会话

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L28: At its core, Monocle is a **GenAI-specific observability layer built on OpenTelemetry**.
> L31: * 🔌 **Instrumentation adapters** — for GenAI frameworks automatically create spans for key operations (agent runs, 
> L39: * 🧩 **Works with the GenAI stack you already use** — LangChain, LlamaIndex, Haystack, Google ADK, OpenAI, Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "monocle2ai/monocle 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-21", "2026-12-05"]
    y-axis "stars" 342 --> 348
    line [345, 343, 345, 346, 347, 346, 345, 345]
```

2026-11-02 345 → 2026-12-05 345（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `547743711cf9` · [字段定义](../../DATASET.md)*
