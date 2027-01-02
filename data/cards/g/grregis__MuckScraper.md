# grregis/MuckScraper

⭐ 179 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/grregis/MuckScraper) · [官网](https://sample.muckscraper.news) · 个人维护

**自托管新闻聚合器：多源归组故事并本地 LLM 生成摘要与偏置评分**

以 Docker 自托管运行的新闻聚合应用：定时从 RSS（可选 NewsAPI/GNews）抓取文章，用嵌入（nomic-embed-text + pgvector）将报道同一事件的文章归组为单一故事，生成每则故事的摘要、左右中三派覆盖对比与深度报告；每家媒体带偏置评级，社论与新闻分列。默认经 Ollama 在本地硬件运行模型，也可改用云端端点；默认需登录访问，部署建议置于内网或 VPN 之后。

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

- 嵌入比对将多源报道归组为单一故事，通讯社通稿按文本重叠去重
- 每家媒体偏置评级，故事展示左右中三派覆盖数并可补抓缺口一侧
- 摘要与深度报告全部由本地模型生成，带质量报告与截断输出剔除机制
- 每日两次发布固定 20 条的均衡版面，历史版面保留可读

## 适用场景

- 在自有服务器上聚合多家媒体并对比左右中三派报道角度
- 用本地 LLM 生成新闻摘要而不把阅读数据交给外部服务
- 自建报纸式新闻站点，按日程发布每日版面

## 场景标签

 · 领域:新闻/内容聚合

## 证据(README 行号)

> L5: > **TL;DR:** MuckScraper pulls news from multiple sources, groups related articles into stories, scores outlet bias,
> L20: - **One story, every outlet.** Each new article is turned into an embedding (`nomic-embed-text`, stored in pgvector
> L70: - **LLM Runtime:** Ollama by default; Gemini, Groq, or any OpenAI-compatible endpoint optional

## 星数曲线

```mermaid
xychart-beta
    title "grregis/MuckScraper 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-30", "2027-01-02"]
    y-axis "stars" 169 --> 179
    line [170, 171, 172, 175, 177, 178, 178]
```

2026-12-04 170 → 2027-01-02 178（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a16d56ae8f39` · [字段定义](../../DATASET.md)*
