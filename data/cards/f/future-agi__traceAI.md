# future-agi/traceAI

⭐ 284 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/future-agi/traceAI) · [官网](https://app.futureagi.com) · 组织维护

**面向 AI 应用的 OpenTelemetry 链路追踪框架**

基于 OpenTelemetry 的 AI 应用链路追踪框架：追踪 LLM 调用、Agent、工具与检索过程，以 span 串联模型调用、检索与工具执行。提供零代码接入（Node.js 预加载及 Python/Java/Go/.NET/Ruby 自动探针）与显式 SDK 插桩两种方式，覆盖 80 个集成家族、5 种语言，Apache 2.0 许可。默认捕获提示词与响应内容，可通过环境变量隐藏输入、输出与错误详情，并支持内容掩码与自建 OpenTelemetry 导出管道。追踪结果发送至 Future AGI 平台，也可使用自备 tracer provider 与 exporter。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenTelemetry span 与 context 追踪 LLM/Agent/工具/检索调用
- 零代码接入：Node.js 预加载及 Python/Java/Go/.NET/Ruby 自动探针
- 80 个集成家族，覆盖模型提供商、Agent 框架、向量库、网关等类别
- 内容掩码与 FI_HIDE_* 环境变量控制捕获内容

## 适用场景

- 为 LLM 应用接入分布式链路追踪
- 排查 Agent 与 RAG 流水线中各环节调用
- 将既有 OpenTelemetry 观测栈与 AI 调用追踪打通

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **OpenTelemetry tracing for AI applications.**
> L5: Trace LLM calls, agents, tools, and retrieval. Keep your application code and your observability stack.
> L185: **80 integration families, with language coverage you can inspect.** Each SDK link opens its package source. A das

## 星数曲线

```mermaid
xychart-beta
    title "future-agi/traceAI 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 268 --> 285
    line [269, 270, 271, 272, 273, 274, 275, 274, 275, 276, 277, 279, 281, 284, 284]
```

2026-12-02 269 → 2026-12-31 284（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `176ab6948329` · [字段定义](../../DATASET.md)*
