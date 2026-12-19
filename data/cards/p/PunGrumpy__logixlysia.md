# PunGrumpy/logixlysia

⭐ 278 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/PunGrumpy/logixlysia) · [官网](https://logixlysia.vercel.app) · 个人维护

**ElysiaJS 框架的日志插件，含 AI 调用用量与成本记录**

面向 ElysiaJS 的日志插件，以 bun add 安装后作为插件挂载即可在 handler 中记录访问日志。支持按路径 glob 过滤（include/exclude）、dev/prod/json 三种预设输出、文件落盘与按大小/年龄轮转、采样控制、自动脱敏（按键名与 PII 模式掩码）、请求 ID、OpenTelemetry 追踪关联，以及内置 9 个远端目的地适配器（Axiom、Datadog、Loki、Sentry 等）。AI 相关能力：记录 AI SDK 调用的 token 数、耗时、工具执行结果与嵌入 token，传入价格表可输出 costUsd。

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

- 内置 9 个日志目的地适配器（Axiom/Datadog/Loki/Sentry 等）
- logFilter 按路径 glob 排除健康检查与静态资源
- autoRedact 按键名与模式掩码敏感值，另有 neural redaction 扩展
- 记录 AI SDK 调用的 token 数、工具耗时与成本（costUsd）

## 适用场景

- 为 ElysiaJS 服务加上访问日志与错误结构化目录
- 按路径过滤掉健康检查日志并对敏感字段脱敏
- 记录应用中 AI 调用的 token 消耗与成本
- 将日志送往 Datadog/Loki 等既有观测平台

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L2:  Logixlysia is a logging library for ElysiaJS
> L82: - **AI usage**: token counts and timings from AI SDK calls, plus each tool's duration and outcome and embedding tok
> L83: - **AI cost**: pass a price table and each AI line also carries `costUsd`. Docs

## 星数曲线

```mermaid
xychart-beta
    title "PunGrumpy/logixlysia 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-17", "2026-12-19"]
    y-axis "stars" 275 --> 279
    line [276, 277, 278, 278]
```

2026-11-20 276 → 2026-12-19 278（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c0bdbf1257a7` · [字段定义](../../DATASET.md)*
