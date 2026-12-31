# PunGrumpy/logixlysia

⭐ 278 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PunGrumpy/logixlysia) · [官网](https://logixlysia.vercel.app) · 个人维护

**ElysiaJS 框架的日志插件：请求访问日志与多目的地输出**

面向 ElysiaJS 应用的日志库，以插件形式接入：为每个请求输出访问行，支持通过 log.mergeContext 累积请求上下文字段。提供 dev/prod/json 三种输出预设，支持按路径 glob 过滤路由日志、文件落盘与轮转、九个内置日志目的地（Axiom、Datadog、Loki、OTLP、Sentry 等）、采样控制与键名/模式脱敏。附带 logixlysia/testing 内存传输用于测试断言，并提供 agent skill 描述 API 约定。运行于 Bun，Node.js 需 @elysiajs/node 适配器。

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

- 按路径 glob 的 logFilter 过滤（include/exclude，exclude 优先）
- 九个内置日志目的地：Axiom、Better Stack、ClickHouse、Datadog、HyperDX、Loki、OTLP、PostHog、Sentry
- 文件日志支持按大小/时间轮转与保留策略，Docker 场景输出 stdout
- 记录 AI SDK 调用的 token 计数、耗时与成本（传价格表后输出 costUsd）

## 适用场景

- 为 ElysiaJS 后端记录请求访问日志与错误
- 将日志发送到 Datadog、Loki 等集中式日志平台
- 测试中断言路由实际写出的日志内容

## 场景标签

 · 领域:Web 开发/日志工具

## 证据(README 行号)

> L2:  Logixlysia is a logging library for ElysiaJS
> L17: Add the plugin, then log from a handler with `log`. Fields you add with `log.mergeContext` land on that request's a
> L84: - **AI usage**: token counts and timings from AI SDK calls, plus each tool's duration and outcome and embedding tok

## 星数曲线

```mermaid
xychart-beta
    title "PunGrumpy/logixlysia 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-17", "2026-12-31"]
    y-axis "stars" 276 --> 279
    line [277, 278, 278]
```

2026-12-02 277 → 2026-12-31 278（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `27fead651194` · [字段定义](../../DATASET.md)*
