# grregis/MuckScraper

⭐ 177 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/grregis/MuckScraper) · [官网](https://sample.muckscraper.news) · 个人维护

**自托管新闻聚合器：多源聚合成故事并本地 LLM 摘要与偏见打分**

以 Docker 部署的自托管新闻聚合应用：定时从 RSS（及可选 NewsAPI/GNews）抓取文章，用 nomic-embed-text 嵌入与 pgvector 将同一事件的报道聚合成单条故事；每条故事生成摘要、左右中三派覆盖分析，媒体立场评分取自 AllSides 或模型；社论单独归类不计入报道。默认使用本地 Ollama 运行 LLM，也可配置 Gemini、Groq 或任意 OpenAI 兼容端点。每日两次生成 20 条故事的平衡版面，历史版面可回看，默认所有页面需登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌入相似度聚合同事件报道，wire copy 按文本重叠去重
- 每媒体左中右立场评分（AllSides + 模型补全），故事展示三派覆盖对比
- 本地 Ollama 摘要与深度报告，含截断/幻觉防护栏与质量报告
- 每日两次发布 20 条故事的平衡版面，历史版面可检索

## 适用场景

- 在自有硬件上聚合多来源新闻并生成 AI 摘要
- 查看同一事件左右中各派媒体的报道对比
- 给媒体来源做政治立场评分与量化统计
- 每天定时获取平衡挑选的新闻版面而非无限信息流

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: > **TL;DR:** MuckScraper pulls news from multiple sources, groups related articles into stories, scores outlet bias,
> L70: - **LLM Runtime:** Ollama by default; Gemini, Groq, or any OpenAI-compatible endpoint optional
> L94: - Docker with the Compose v2 plugin (`docker compose`). PostgreSQL with pgvector runs as part of the stack.

## 星数曲线

```mermaid
xychart-beta
    title "grregis/MuckScraper 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-21"]
    y-axis "stars" 167 --> 178
    line [168, 169, 170, 171, 172, 175, 177, 177]
```

2026-11-22 168 → 2026-12-21 177（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d680ee7c19f9` · [字段定义](../../DATASET.md)*
