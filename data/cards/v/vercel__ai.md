# vercel/ai

⭐ 28,710 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/vercel/ai) · [官网](https://ai-sdk.dev) · 组织维护

**TypeScript 开发者接入与运行 AI 模型的统一工具库**

面向 TypeScript 开发者的 AI 模型调用库，覆盖 Node.js 脚本、后端 API、多步 Agent 与全栈 Web 应用。核心机制：用 Zod/Valibot/JSON Schema 校验的结构化输出、自动多步工具循环（tool() + ToolLoopAgent）、流式异步迭代接口，以及文本之外的 embeddings、reranking、图像、语音、转录、视频等 API。默认经 Vercel AI Gateway 以 'provider/model' 字符串访问模型，也可通过 @ai-sdk/* 官方 provider 包直连；附带 mock 模型、MCP 客户端、OpenTelemetry 与本地 DevTools。要求 Node.js 22+。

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

- 通过 Vercel AI Gateway 以 'provider/model' 字符串访问 100+ 模型
- 类型安全的结构化输出（Zod/Valibot/JSON Schema 校验）
- 自动多步工具循环与 Agent 执行（ToolLoopAgent）
- 可选 UI 层：React/Vue/Svelte/Angular 的流式 hooks

## 适用场景

- 在 Node.js 或全栈 Web 应用中统一调用多家模型
- 构建带工具调用的多步 Agent
- 开发文本/图像/语音等多模态 AI 应用
- 用 ai/test 的 mock 模型做无网络测试

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: The AI SDK is the TypeScript library for working with AI models—whether you're building a Node.js script, a backend 
> L18: - **Any model, zero lock-in** — Access 100+ models out of the box through Vercel AI Gateway with `'provider/model'`
> L102: By default, the AI SDK uses the Vercel AI Gateway so you can call models from OpenAI, Anthropic, Google, and more 

## 星数曲线

```mermaid
xychart-beta
    title "vercel/ai 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 28097 --> 28765
    line [28152, 28207, 28238, 28256, 28269, 28281, 28300, 28331, 28351, 28378, 28391, 28412, 28436, 28474, 28493, 28512, 28527, 28542, 28565, 28583, 28618, 28638, 28649, 28659, 28679, 28693, 28710]
```

2026-11-25 28,152 → 2026-12-24 28,710（+558）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `317c96e38219` · [字段定义](../../DATASET.md)*
