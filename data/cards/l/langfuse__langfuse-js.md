# langfuse/langfuse-js

⭐ 186 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/langfuse/langfuse-js) · [官网](https://langfuse.com/docs/observability/sdk/overview) · 组织维护

**Langfuse 官方 JS/TS SDK 单仓库：接入 LLM 可观测平台**

Langfuse JS/TS 客户端库的模块化 monorepo，包含 7 个 npm 包：API 客户端（@langfuse/client）、浏览器公钥打分 SDK、基于 OpenTelemetry 的插桩（@langfuse/tracing）与导出（@langfuse/otel），以及 OpenAI SDK、LangChain、Vercel AI SDK 的集成包。当前主版本 v6 要求 Node.js 22+，且需要 Langfuse v4.59.0+ 服务端配合；旧的无作用域包已标记 deprecated。README 另含 AI Gateway 使用说明与 pnpm 开发流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个 npm 包覆盖 Node/浏览器/通用 JS 环境
- 基于 OpenTelemetry 的实时 ingest 路径（@langfuse/otel）
- 提供 OpenAI SDK、LangChain、Vercel AI SDK 集成包
- v5→v6 迁移指南与旧 v3 包 deprecation 声明

## 适用场景

- 为 LLM 应用接入 Langfuse 追踪与打分
- 在 Node.js 22+ 环境通过 OpenTelemetry 上报调用链
- 浏览器端用公钥上报用户评分

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: Modular mono repo for the Langfuse JS/TS client libraries.
> L20: > **Latest install:** `npm install @langfuse/tracing @langfuse/otel "@opentelemetry/sdk-node@<0.300"` (OpenTelemetr

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-js 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 179 --> 187
    line [180, 181, 182, 183, 184, 185, 186, 186]
```

2026-11-27 180 → 2026-12-26 186（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `11e81956474d` · [字段定义](../../DATASET.md)*
