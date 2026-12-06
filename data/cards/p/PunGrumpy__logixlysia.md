# PunGrumpy/logixlysia

⭐ 277 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/PunGrumpy/logixlysia) · [官网](https://logixlysia.vercel.app) · 个人维护

**面向 ElysiaJS 的 Bun 请求日志插件**

以 Elysia 插件形式提供的日志库，运行在 Bun 与 ElysiaJS 上：在 handler 中通过 log 记录并可用 mergeContext 附加请求字段到访问行；支持 dev/prod/json 输出预设、按路径 glob 过滤路由（include/exclude）、按大小/时间/数量轮转的文件日志、9 种远端目的地适配器（Datadog、Loki、ClickHouse 等）、采样与 PII 掩码；内置测试用内存 transport；兼容 Elysia 1.4 与 2 预发布版，WebSocket 日志需 Bun 1.4.4+。MIT 许可。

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

- logFilter 按路径 glob 排除健康检查与静态资源
- 文件日志支持按大小/时间/数量轮转
- 9 种远端目的地适配器（Datadog/Loki/ClickHouse/OTLP 等）
- logixlysia/testing 内存 transport 便于断言路由日志

## 适用场景

- 为 ElysiaJS/Bun 后端服务接入结构化请求日志
- 把日志投递到 Datadog、Loki 等现有观测平台
- 测试中断言某路由写入了哪些日志

## 场景标签

 · 领域:开发工具/日志与可观测性

## 证据(README 行号)

> L2:  Logixlysia is a logging library for ElysiaJS
> L8: bun add logixlysia
> L72: - **Redaction**: `autoRedact` masks PII by pattern; `logixlysia/desertant` adds neural redaction. Config docs, Neur
> L75: - **OpenTelemetry**: trace correlation and AI usage metrics on the access log. Docs

## 星数曲线

```mermaid
xychart-beta
    title "PunGrumpy/logixlysia 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-30", "2026-12-06"]
    y-axis "stars" 272 --> 278
    line [273, 275, 276, 277, 277]
```

2026-11-06 273 → 2026-12-06 277（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c31986d0f2a7` · [字段定义](../../DATASET.md)*
