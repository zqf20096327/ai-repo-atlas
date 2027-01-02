# 8monkey-ai/hebo-gateway

⭐ 28 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/8monkey-ai/hebo-gateway) · [官网](https://hebo.ai/gateway) · 组织维护

**可嵌入应用的 AI 网关框架：自控模型、路由与请求生命周期**

以库形式嵌入应用的 AI 网关框架（bun/npm 安装 @hebo-ai/gateway），提供 OpenAI 兼容 /chat/completions、/embeddings、/audio/transcriptions，Open Responses /responses 与 Anthropic 兼容 /messages 端点；可挂载到 Hono、Elysia、Next.js、TanStack 应用，内置多家 provider 适配器并兼容任意 Vercel AI SDK provider；模型目录从 models.dev 加载，新模型无需升级网关；通过 hook 系统自定义路由、鉴权、限流，支持 OTel GenAI 语义约定的可观测性。面向需要在应用内自托管网关而非依赖托管服务的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 兼容多端点，可嵌入 Hono/Elysia/Next.js/TanStack
- 内置 18 家 provider 适配器，兼容任意 Vercel AI SDK provider
- 模型目录来自 models.dev，新模型无需发布网关新版本
- hook 系统自定义路由/鉴权/限流，OTel GenAI 可观测性（Langfuse 兼容）

## 适用场景

- 在自己的应用内自建 AI 网关并完全掌控路由逻辑
- 用统一 canonical 模型 ID 在多 provider 间路由与回退
- 为现有 Web 应用补齐 OpenAI/Anthropic 兼容接口层

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Hebo Gateway is an open-source, embeddable AI gateway framework built to live inside your app. It gives you full con
> L22: - 🪝 Hook system to customize routing, auth, rate limits, and shape responses.

## 星数曲线

```mermaid
xychart-beta
    title "8monkey-ai/hebo-gateway 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-28", "2027-01-02"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-04 27 → 2027-01-02 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fac4478f01a4` · [字段定义](../../DATASET.md)*
