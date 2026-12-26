# grregis/MuckScraper

⭐ 177 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/grregis/MuckScraper) · [官网](https://sample.muckscraper.news) · 个人维护

**自托管新闻聚合器：多源聚合并用本地 LLM 生成摘要与偏向分析**

以 Flask + PostgreSQL/pgvector 构建的自托管应用：按 RSS（及可选 NewsAPI/GNews）定时抓取文章，用 nomic-embed-text 嵌入做跨媒体事件聚类成故事，为每条故事生成摘要、左/中/右报道分布及深度报告，评论文章单独归类。默认通过 Ollama 在本地硬件运行，也可切换 Gemini、Groq 等 OpenAI 兼容端点；以 Docker Compose 部署，默认要求登录，文中提示不宜直接暴露于公网，建议置于内网或 VPN 后。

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

- 多源文章嵌入聚类合并为单条故事（nomic-embed-text + pgvector）
- 本地 LLM 生成故事摘要与左/中/右报道对比及深度报告
- 内置防截断/编造摘要的护栏与数据质量报告
- 每日两次自动发布 20 条故事的平衡版面

## 适用场景

- 自建新闻聚合站，避免多家媒体重复报道刷屏
- 跟踪同一事件在左/中/右媒体上的不同报道角度
- 在本地硬件上隐私化地抓取和阅读新闻

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: > **TL;DR:** MuckScraper pulls news from multiple sources, groups related articles into stories, scores outlet bias,
> L70: - **LLM Runtime:** Ollama by default; Gemini, Groq, or any OpenAI-compatible endpoint optional
> L94: - Docker with the Compose v2 plugin (`docker compose`). PostgreSQL with pgvector runs as part of the stack.

## 星数曲线

```mermaid
xychart-beta
    title "grregis/MuckScraper 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-26"]
    y-axis "stars" 169 --> 178
    line [170, 171, 172, 175, 177, 177]
```

2026-11-27 170 → 2026-12-26 177（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5c8779ab72fd` · [字段定义](../../DATASET.md)*
