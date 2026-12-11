# Arize-ai/openinference

⭐ 1,361 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Arize-ai/openinference) · [官网](http://openinf.dev/) · 组织维护

**基于 OpenTelemetry 追踪 AI 应用 LLM 调用与 Agent 步骤的埋点库**

OpenInference 是一套构建在 OpenTelemetry 之上的 AI 可观测性规范与埋点库，定义了 LLM 调用、工具使用、检索与推理步骤如何记录为 trace（span 类型与属性约定），并提供语义约定包与机器可读 schema。提供 Python、JavaScript、Java、Go 四种语言的埋点库，覆盖多家模型提供方与 Agent 框架；trace 可接入 Arize Phoenix、Arize AX 或任何兼容 OpenTelemetry 的后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规范定义 LLM/Agent/工具/检索的 span 类型与输入输出、token 计数属性
- 提供 Python/JavaScript/Java/Go 四语言的自动埋点库
- 兼容任何 OpenTelemetry 后端，原生支持 Arize Phoenix 与 Arize AX
- 约定以版本化 schema registry 发布，语义约定包由其生成

## 适用场景

- 为 LLM 应用与 Agent 框架接入统一格式的调用链追踪
- 在 OpenTelemetry 兼容的可观测后端中记录 LLM 调用、工具与检索步骤
- 跨框架、跨语言的 AI 应用追踪数据需要格式一致时

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L9: OpenInference builds on OpenTelemetry to trace AI agents: their LLM calls, tool use,
> L27: Instrumentation libraries trace popular model providers and agent frameworks automatically, following the

## 星数曲线

```mermaid
xychart-beta
    title "Arize-ai/openinference 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1314 --> 1365
    line [1318, 1321, 1322, 1323, 1325, 1330, 1332, 1333, 1332, 1335, 1337, 1339, 1342, 1343, 1346, 1347, 1351, 1352, 1353, 1356, 1360, 1361, 1361]
```

2026-11-12 1,318 → 2026-12-11 1,361（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `dda548da00ca` · [字段定义](../../DATASET.md)*
