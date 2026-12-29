# shramanb113/ZENITH

⭐ 35 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/shramanb113/ZENITH) · [官网](https://shramanb113.github.io/ZENITH/) · 个人维护

**面向 AI Agent 的本地混合检索库：带引用与拒答**

ZENITH 是嵌入应用进程内运行的本地检索库，对代码、文档、HTML、PDF（含 OCR 图片）建本地索引文件，每次查询混合关键词、拼写容错、音似与语义匹配，返回带文件与行号引用的编号片段并按 token 预算裁剪，relevance 分数支持在无答案时明确拒答。以 npm、pip、Go 包及预编译二进制分发，提供 MCP server 注册到 Claude Code、Cursor、Codex，以及 LangChain、Vercel AI SDK、Mastra 适配器。内置 gte-small 嵌入模型离线运行；语义搜索可选 Ollama 或 OpenAI 兼容 API。内置模型仅支持英语，其他语言 relevance 不可靠。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 关键词/拼写容错/音似/语义四种匹配混合检索，返回带文件行号的编号引用
- relevance 分数针对用户自身索引校准，无答案时可明确拒答
- 提供 MCP server 与 LangChain/Vercel AI SDK/Mastra 适配器
- 内置 gte-small 模型离线运行，无需服务器与 API key；索引为单文件带 WAL 崩溃恢复

## 适用场景

- 给编码 Agent 添加本地代码与文档检索并要求引用出处
- 在应用内对本地 PDF/文档库做带相关度判定的问答检索
- 不希望文本离开本机的私有检索场景

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Search for AI agents that runs inside your app.**
> L58: The LangChain, Vercel AI SDK and Mastra adapters are on npm: `@zenith-search/langchain`, `@zenith-search/ai-sdk` an
> L166: A small model (gte-small) is built in and needs no server and no key: it runs when you choose nothing. For meaning

## 星数曲线

```mermaid
xychart-beta
    title "shramanb113/ZENITH 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-12-26 35 → 2026-12-29 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `86e3cfe3c4e0` · [字段定义](../../DATASET.md)*
