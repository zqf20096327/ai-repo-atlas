# dgesteves/ondocs

⭐ 13 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dgesteves/ondocs) · [官网](https://ondocs.vercel.app) · 个人维护

**为自托管文档站点生成带引用的 Ask AI 与 MCP 服务**

从 Starlight/Docusaurus/VitePress/Next.js 等站点构建静态索引 ask-index.json，派生三个产物：⌘I 问答框（流式答案+编号引用）、面向 coding agents 的 MCP 服务器（search/fetch/list_pages）、以及 llms.txt 与每页 .md 副本。检索在单个部署函数内运行，BM25 与向量经倒数排名融合合并，关键词检索默认不调用模型；多数离题问题在调用模型前返回“我不知道”。用户自带模型 key，无厂商账户、无向量数据库，限流与预算默认开启。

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

- 一个静态索引同时驱动 Ask 框、MCP 服务器与 llms.txt
- BM25+向量倒数排名融合，关键词检索不调用模型
- 使用 OpenAI/Anthropic/Gemini/Grok/Workers AI 等任意 AI SDK 提供商的自有 key
- 默认限流、每日预算、缓存与文本-only 输出等安全默认

## 适用场景

- 给自己的产品/API 文档站加上带引用的 Ask AI，而不托管助手
- 让 Cursor/Claude Code 等 agent 通过 MCP 检索你的文档
- 为站点生成 llms.txt 和 Markdown 页面供 agent 消费
- GitHub Pages 静态站点用 Workers AI 部署免 key 端点

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **Open-source Ask AI for your docs.** Cited answers on your own model key, and an MCP server for coding agents, from
> L44: - **An MCP server for agents.** `search`, `fetch` and `list_pages` over the same index, for coding agents and ChatG
> L121: The same index, served to agents with `createMcpHandler`:

## 星数曲线

```mermaid
xychart-beta
    title "dgesteves/ondocs 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `67c3a0bb0640` · [字段定义](../../DATASET.md)*
