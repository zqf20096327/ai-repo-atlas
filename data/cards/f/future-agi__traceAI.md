# future-agi/traceAI

⭐ 284 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/future-agi/traceAI) · [官网](https://app.futureagi.com) · 组织维护

**基于 OpenTelemetry 的 AI 应用调用链追踪框架**

为 AI 应用提供基于 OpenTelemetry 的追踪能力，覆盖 LLM 调用、agent、工具与检索过程，以 span 和 context 串联请求链路。提供 Node.js 及多语言的零代码接入（preload/javaagent/启动钩子等方式）和显式 SDK 插桩两种路径，支持内容脱敏与自建 OpenTelemetry 导出管道，示例将 trace 发送至 Future AGI 平台。提供 Python/TypeScript/Java/Go/C# 五种语言的 SDK，含 80 个集成族。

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

- 零代码接入：Node.js preload、Python CLI、Java javaagent、Go import、.NET 启动钩子、Ruby RUBYOPT
- 80 个集成族，覆盖模型提供商、agent 框架、向量数据库、网关、coding agent 等类别
- OpenTelemetry 原生，可自带 tracer provider 与 exporter
- 内容脱敏开关（FI_HIDE_INPUTS/OUTPUTS/ERROR_DETAILS）

## 适用场景

- 为 LLM/agent 应用补充调用链可观测性而不改业务代码
- 排查多 span 嵌套的 agent/tool/检索链路问题
- 将既有 OpenTelemetry 管道接入 AI 调用追踪

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **OpenTelemetry tracing for AI applications.**
> L5: Trace LLM calls, agents, tools, and retrieval. Keep your application code and your observability stack.
> L185: **80 integration families, with language coverage you can inspect.** Each SDK link opens its package source. A das

## 星数曲线

```mermaid
xychart-beta
    title "future-agi/traceAI 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 269 --> 285
    line [270, 271, 272, 273, 274, 275, 274, 275, 276, 277, 279, 281, 284, 284]
```

2026-12-04 270 → 2027-01-02 284（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `79a380446697` · [字段定义](../../DATASET.md)*
