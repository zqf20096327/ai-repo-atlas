# Teycir/ArxivExplorer

⭐ 37 · TypeScript · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/Teycir/ArxivExplorer) · [官网](https://arxivexplorer.arxivexplorer.workers.dev/) · 个人维护

**面向研究者的 arXiv 论文语义搜索引擎，附 AI 摘要**

部署在 Cloudflare Workers 上的 arXiv 论文搜索网站：FTS5 关键词检索与 Vectorize 向量语义检索混合使用，提供预生成的结构化摘要（TL;DR、贡献、方法、局限）、实体抽取、科学论断支持/反驳分类、论文对比与相关论文推荐。数据管道每小时从 arXiv API 拉取论文，用 Workers AI 或本地 Ollama 批量生成摘要与嵌入。无需登录即可使用，摘要为预生成而非实时推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FTS5 关键词 + Vectorize 向量的混合检索
- 预生成结构化摘要：TL;DR、贡献、方法、局限、入门/技术版解释
- 科学论断的支持/反驳分类工具
- 本地 Ollama 批量处理管道用于绕过 Workers AI 免费层速率限制

## 适用场景

- 按语义查找 arXiv 论文并快速获取要点摘要
- 对比多篇论文的方法与结论
- 追踪作者统计信息与主题合集

## 场景标签

`语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L25: **Fast semantic arXiv paper search with AI-powered summaries — no login required.**
> L63: - **Hybrid Search** — Combines FTS5 keyword search and Vectorize semantic search for accurate results
> L181: - **Vector Search**: Cloudflare Vectorize
> L183: - **AI**: Workers AI (Llama 3.1 + BGE embeddings) for live inference; local Ollama for bulk ingestion

## 星数曲线

```mermaid
xychart-beta
    title "Teycir/ArxivExplorer 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-12 37 → 2026-12-11 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0a3a9751593e` · [字段定义](../../DATASET.md)*
