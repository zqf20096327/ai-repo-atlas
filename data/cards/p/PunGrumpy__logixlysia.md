# PunGrumpy/logixlysia

⭐ 277 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/PunGrumpy/logixlysia) · [官网](https://logixlysia.vercel.app) · 个人维护

**面向 ElysiaJS 开发者的请求日志插件库**

ElysiaJS 的日志插件，通过 bun add 安装后在 handler 中以 log 记录请求。核心机制：log.mergeContext 将字段累积进该请求的访问日志行；logFilter 用路径 glob 排除健康检查与静态资源；支持 dev/prod/json 预设、文件日志与按大小/时间轮转、九个内置日志后端适配器、采样与 PII 脱敏；提供 logixlysia/testing 内存传输用于断言路由日志。运行于 Bun，WebSocket 日志在 Elysia 2 上需 Bun 1.4.4+。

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

- mergeContext 请求上下文与路径 glob 日志过滤（logFilter）
- 九个内置日志目的地适配器（Datadog、Loki、Sentry、ClickHouse 等）
- 文件日志按大小/时间轮转，head/tail 采样控制日志量
- AI usage 记录 AI SDK 调用的 token 数与耗时，配合价格表输出 costUsd

## 适用场景

- 为 ElysiaJS 后端记录结构化访问日志
- 把应用日志投递到 Datadog/Loki/ClickHouse 等平台
- 统计服务中 AI 调用的 token 用量与成本
- 在测试中断言路由产生的日志内容

## 场景标签

 · 领域:Web 开发/日志与可观测性

## 证据(README 行号)

> L2:  Logixlysia is a logging library for ElysiaJS
> L81: - **AI usage**: token counts and timings from AI SDK calls on the request's log. Docs
> L70: - **Adapters**: nine built-in destinations, Axiom, Better Stack, ClickHouse, Datadog, HyperDX, Loki, OTLP, PostHog,

## 星数曲线

```mermaid
xychart-beta
    title "PunGrumpy/logixlysia 星数(近 3 点)"
    x-axis ["2026-11-15", "2026-11-30", "2026-12-14"]
    y-axis "stars" 275 --> 278
    line [276, 277, 277]
```

2026-11-15 276 → 2026-12-14 277（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `6d75e50b2014` · [字段定义](../../DATASET.md)*
