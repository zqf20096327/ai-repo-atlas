# Abraxas-365/langchain-rust

⭐ 1,392 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Abraxas-365/langchain-rust) · 组织维护

**LangChain 的 Rust 实现：为 Rust 开发者提供 LLM 应用构建框架**

LangChain 的 Rust 语言实现，以 crates.io 库发布，提供 LLM 接入（OpenAI、Azure、Ollama、Claude 等）、Embeddings、12 种向量存储、LLM/SQL/路由/Constitutional 等多种 Chain、输出解析器、持久化记忆、带工具调用的 Agent 及语义路由；文档加载器覆盖 PDF、Pandoc、HTML、CSV、Git commits、源码、Notion 导出等格式。安装依赖 serde_json，各向量存储通过 cargo feature flag 按需启用，sqlite-vss/sqlite-vec 需额外下载库文件。面向使用 Rust 构建 LLM 应用的开发者。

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

- 接入 OpenAI/Azure/Ollama/Claude 等 LLM，支持响应缓存与推理/提示缓存
- 12 种向量存储后端（MongoDB Atlas、Pinecone、Qdrant、Redis 等）按 feature flag 启用
- 多种 Chain 模式（LLM、SQL、Q&A、Map-reduce、路由、Constitutional）与带工具的 Agent
- 文档加载器覆盖 PDF、Pandoc、HTML、CSV、源码、Git commits、Notion 导出

## 适用场景

- 用 Rust 构建 LLM 对话与问答应用
- 在 Rust 项目中接入向量检索与 RAG 流程
- 构建带自定义工具的 LLM Agent
- 对 PDF/HTML/CSV 等文档做加载与检索

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L13: This is the Rust language implementation of LangChain.
> L17: - LLMs
> L178: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Abraxas-365/langchain-rust 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1365 --> 1394
    line [1367, 1372, 1374, 1376, 1377, 1380, 1383, 1382, 1384, 1386, 1389, 1390, 1392, 1391, 1392, 1392]
```

2026-12-03 1,367 → 2027-01-01 1,392（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bcd8e8dc4992` · [字段定义](../../DATASET.md)*
