# vercel/ai

⭐ 28,583 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/vercel/ai) · [官网](https://ai-sdk.dev) · 组织维护

**给 TypeScript 开发者的构建 AI 应用与 Agent 的工具库**

Vercel 出品的 TypeScript 库，用于在 Node.js 脚本、后端 API、多步 Agent 或全栈 Web 应用中接入 AI 模型。核心机制包括基于 Zod/Valibot/JSON Schema 的类型安全结构化输出、tool() 定义的自动多步工具循环（ToolLoopAgent）、流式异步迭代接口，以及覆盖 embeddings、图像生成、语音、转录、视频等模态的 API。默认经由 Vercel AI Gateway 调用模型（单一 API key），也可通过 @ai-sdk/openai 等 provider 包直连。需 Node.js 22+。UI 层为可选包，支持 React/Svelte/Vue/Angular。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.3 天,年发版 100,469 位贡献者
- 涨星:近 1 天 **+21**(自 20261016 起算)
- 安装:npm 包 `ai` 月下载 121,188,982

## 能力要点

- 类型安全结构化输出，支持 Zod、Valibot 或 JSON Schema 校验
- tool() 定义类型化工具，自动执行多步工具循环
- 同一库覆盖 embeddings、reranking、图像/语音/视频生成、转录与 Realtime
- 通过 Vercel AI Gateway 以 'provider/model' 字符串调用多家模型，或经 provider 包直连

## 适用场景

- 在 Next.js/React 前端中集成流式聊天与生成式 UI
- 用类型化工具构建多步 Agent 后端
- 在无网络的测试环境中用 mock 模型测试 AI 功能

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: The AI SDK is the TypeScript library for working with AI models—whether you're building a Node.js script, a backend 
> L11: Even if you only use a single model provider, AI SDK gives you a cleaner, safer TypeScript API than raw REST SDKs:
> L18: - **Any model, zero lock-in** — Access 100+ models out of the box through Vercel AI Gateway with `'provider/model'`

## 星数曲线

```mermaid
xychart-beta
    title "vercel/ai 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 27994 --> 28636
    line [28047, 28073, 28091, 28112, 28118, 28131, 28152, 28207, 28238, 28256, 28269, 28281, 28300, 28331, 28351, 28378, 28391, 28412, 28436, 28474, 28493, 28512, 28527, 28542, 28565, 28583]
```

2026-11-18 28,047 → 2026-12-17 28,583（+536）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b4bf5d2dc49e` · [字段定义](../../DATASET.md)*
