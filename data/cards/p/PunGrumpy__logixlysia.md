# PunGrumpy/logixlysia

⭐ 278 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/PunGrumpy/logixlysia) · [官网](https://logixlysia.vercel.app) · 个人维护

**为 ElysiaJS 提供请求日志、文件轮转与多后端输出的日志插件**

以 ElysiaJS 插件形式提供的日志库：为每个请求输出访问行，支持 mergeContext 累积请求上下文、按路径 glob 过滤路由（include/exclude）、dev/prod/json 三种预设输出。提供文件日志（按大小或时间轮转）、9 个内置日志目的地适配器（Axiom、Datadog、Loki、Sentry、ClickHouse 等）、采样、脱敏（autoRedact）、请求 ID、OpenTelemetry trace 关联，以及面向测试的内存 transport（logixlyslysia/testing）。附带 AI SDK 调用的 token 计数与成本记录功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按路径 glob 的 logFilter 路由日志过滤，exclude 优先于 include
- 9 个内置日志目的地适配器（Axiom、Datadog、Loki、OTLP、Sentry 等）
- 文件日志按大小或时间轮转，按数量或时间保留
- autoRedact 按键名与模式脱敏，支持测试用内存 transport

## 适用场景

- 为 ElysiaJS/Bun 后端服务接入结构化请求日志
- 将日志集中发送到 Datadog、Loki 等日志平台
- 在测试中断言某路由实际输出的日志内容

## 场景标签

 · 领域:开发工具/日志与可观测性

## 证据(README 行号)

> L2:  Logixlysia is a logging library for ElysiaJS
> L81: - **AI usage**: token counts and timings from AI SDK calls on the request's log. Docs
> L64: ## `✨` Features

## 星数曲线

```mermaid
xychart-beta
    title "PunGrumpy/logixlysia 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-30", "2026-12-17", "2026-12-18"]
    y-axis "stars" 275 --> 279
    line [276, 277, 278, 278]
```

2026-11-19 276 → 2026-12-18 278（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e0bc6c9ca62d` · [字段定义](../../DATASET.md)*
