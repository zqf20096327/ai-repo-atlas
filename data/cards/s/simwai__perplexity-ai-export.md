# simwai/perplexity-ai-export

⭐ 64 · TypeScript · NOASSERTION · 推送 2026-10-28 · [GitHub](https://github.com/simwai/perplexity-ai-export) · 个人维护

**导出 Perplexity 对话历史为 Markdown 并支持语义检索/RAG 问答**

基于 Playwright 的抓取工具，将 Perplexity.ai 对话历史导出为结构化 Markdown 文件，支持并行抓取、SHA-256 内容哈希增量跳过与检查点续传。可选启用本地向量索引后，通过 Ollama 或 OpenAI 兼容 API 实现语义搜索、HyDE 检索增强、本地 ONNX 交叉编码器重排序及带来源引用的 RAG 对话。基础抓取与关键词搜索无需 AI 提供方即可使用；无头模式因 Cloudflare 保护暂不可用，需手动完成验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Playwright 并行抓取对话，检查点续传与内容哈希增量更新
- 可选 RAG 层：HyDE、语义向量搜索、本地 ONNX 交叉编码器重排序
- 生成式回答引用历史来源标题，支持多轮对话式检索
- AI 提供方可选：本地 Ollama 或 OpenAI 兼容 API

## 适用场景

- 找回自己在 Perplexity 上的旧对话
- 把自己的提问历史建成可语义检索的个人知识库
- 用 RAG 对话方式总结跨多个历史线程的内容

## 场景标签

`网页抓取` `RAG` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L13: This tool is designed to externalize your Perplexity.ai conversation history into organized, semantically searchabl
> L59: An AI provider is **optional**. It is only required if you want to use the Semantic Search or RAG (Retrieval-Augmen

## 星数曲线

```mermaid
xychart-beta
    title "simwai/perplexity-ai-export 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-01"]
    y-axis "stars" 58 --> 65
    line [60, 61, 59, 63, 64, 64]
```

2026-10-29 60 → 2026-12-01 64（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7259b589a968` · [字段定义](../../DATASET.md)*
