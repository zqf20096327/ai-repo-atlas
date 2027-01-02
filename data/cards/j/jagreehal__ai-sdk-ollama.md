# jagreehal/ai-sdk-ollama

⭐ 135 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/jagreehal/ai-sdk-ollama) · [官网](https://www.npmjs.com/package/ai-sdk-ollama) · 个人维护

**为开发者提供 Ollama 的 Vercel AI SDK 接入层**

基于官方 ollama npm 包实现的 Vercel AI SDK provider，让开发者通过统一的 AI SDK 接口调用本地 Ollama 模型。在标准 provider 之上提供封装函数：工具调用响应合成、JSON 级联修复、内置网页搜索工具、基于嵌入的重排序、带概率的决策模型输出、中间件系统与 ToolLoopAgent 自主循环。支持 Node.js 与浏览器环境，可访问 mirostat、num_ctx 等 Ollama 原生参数。运行前提为本地已安装并运行 Ollama、Node.js 22+ 及对应大版本的 ai 包；网页搜索功能需设置 OLLAMA_API_KEY。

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

- 工具调用响应合成与 JSON 级联修复（jsonrepair + Ollama 专用回退）
- 内置网页搜索/fetch 工具与基于嵌入相似度的文档重排序
- experimental_decide 输出带概率的类型化决策结果，experimental_extract 抽取类型化字段
- 中间件系统与 ToolLoopAgent 工具循环 agent

## 适用场景

- 在 AI SDK 项目中把本地 Ollama 作为模型后端接入
- 为 Ollama 模型补齐工具调用与结构化输出的边界情况处理
- 在浏览器中直接调用 Ollama 做文本生成演示
- 构建带工具循环的自主 agent 与 RAG 管线

## 场景标签

`RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: A Vercel AI SDK provider for Ollama, built on the official `ollama` package. Type-safe, cross-provider compatible, w
> L12: > Each `ai-sdk-ollama` major targets one AI SDK major. Every line stays published on npm, so pick the one that matc
> L237: - AI SDK v7 (`ai` package)

## 星数曲线

```mermaid
xychart-beta
    title "jagreehal/ai-sdk-ollama 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 134 --> 136
    line [135, 135]
```

2026-12-04 135 → 2027-01-02 135（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3b20464b0e90` · [字段定义](../../DATASET.md)*
