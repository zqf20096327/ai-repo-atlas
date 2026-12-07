# jagreehal/ai-sdk-ollama

⭐ 135 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jagreehal/ai-sdk-ollama) · [官网](https://www.npmjs.com/package/ai-sdk-ollama) · 个人维护

**让 Vercel AI SDK 接入 Ollama 的 provider 库**

基于官方 ollama 包构建的 Vercel AI SDK provider，开发者通过统一的 AI SDK 接口调用本地或云端 Ollama 模型。在标准 provider 之上提供包装函数：工具调用后合成完整响应、级联 JSON 修复、网页搜索工具、基于嵌入的文档重排、带概率的 typed 决策模型、中间件系统与 ToolLoopAgent 循环。类型安全，Node.js 与浏览器均可运行。版本与 AI SDK 主版本一一对应，旧主版本仅维护性修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 generateText/streamText 包装函数，为工具调用合成完整响应
- 级联 JSON 修复（jsonrepair + Ollama 专属回退）处理畸形输出
- 内置基于 Ollama web search API 的搜索/抓取工具与嵌入重排
- 暴露 mirostat、repeat_penalty、num_ctx 等 Ollama 原生参数

## 适用场景

- 用 Vercel AI SDK 统一接口调用本地 Ollama 模型
- 构建需要工具调用与结构化输出的 agent 应用
- 为 RAG 流水线添加文档重排
- 接入 MCP 工具并在浏览器中运行 AI 应用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: A Vercel AI SDK provider for Ollama, built on the official `ollama` package. Type-safe, cross-provider compatible, w
> L12: > Each `ai-sdk-ollama` major targets one AI SDK major. Every line stays published on npm, so pick the one that matc

## 星数曲线

```mermaid
xychart-beta
    title "jagreehal/ai-sdk-ollama 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-23", "2026-11-29", "2026-12-03", "2026-12-07"]
    y-axis "stars" 130 --> 136
    line [131, 132, 133, 134, 135, 135]
```

2026-11-07 131 → 2026-12-07 135（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `89bb64c67492` · [字段定义](../../DATASET.md)*
