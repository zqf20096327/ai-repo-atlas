# jagreehal/ai-sdk-ollama

⭐ 135 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jagreehal/ai-sdk-ollama) · [官网](https://www.npmjs.com/package/ai-sdk-ollama) · 个人维护

**让 Vercel AI SDK 接入 Ollama 的 provider 库**

基于官方 ollama npm 包实现的 Vercel AI SDK provider，使开发者用统一的 AI SDK 接口调用本地或云端 Ollama 模型。按 AI SDK 主版本维护对应大版本（4.x 对 ai@^7，3.x 对 ai@^6）。在标准 provider 之上提供增强 generateText/streamText 包装、工具调用响应合成、JSON 级联修复、基于 Ollama web search API 的搜索工具、重排序、决策模型、中间件与 ToolLoopAgent。支持 Node.js 与浏览器（浏览器需处理 CORS）。前置要求本地运行 Ollama 与 Node.js 22+。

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

- 跨 provider 兼容的 Ollama provider，保留 mirostat/repeat_penalty/num_ctx 等原生参数
- 工具调用响应合成与自动 JSON 修复（jsonrepair + Ollama 专属回退）
- 基于 Ollama web search API 的内置搜索/fetch 工具与重排序
- ToolLoopAgent 自主 agent 与中间件系统（defaultSettings/extractReasoning）

## 适用场景

- 用 Vercel AI SDK 统一接口调用本地 Ollama 模型
- 在浏览器应用中通过 Ollama 生成文本（含 CORS 配置）
- 为 Ollama 模型构建带工具循环的自主 agent
- 对文档做嵌入重排序以改进 RAG 检索

## 场景标签

 · 领域:LLM 基础设施/推理接入

## 证据(README 行号)

> L8: A Vercel AI SDK provider for Ollama, built on the official `ollama` package. Type-safe, cross-provider compatible, w
> L12: > Each `ai-sdk-ollama` major targets one AI SDK major. Every line stays published on npm, so pick the one that matc
> L235: - Ollama installed and running locally

## 星数曲线

```mermaid
xychart-beta
    title "jagreehal/ai-sdk-ollama 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-25"]
    y-axis "stars" 132 --> 136
    line [133, 134, 135, 135]
```

2026-11-26 133 → 2026-12-25 135（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f099a96cace3` · [字段定义](../../DATASET.md)*
