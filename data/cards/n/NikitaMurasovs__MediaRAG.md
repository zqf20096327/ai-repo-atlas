# NikitaMurasovs/MediaRAG

⭐ 10 · Python · GPL-3.0 · 推送 2026-08-08 · [GitHub](https://github.com/NikitaMurasovs/MediaRAG) · 个人维护

**本地运行的 RSS 新闻情报流水线：抓取、聚类并生成简报**

本地优先的新闻媒体研究流水线：从配置的 RSS 源抓取文章，用 Newspaper4k 提取全文，标准化为 Markdown 并清洗去重，切分为段落窗口，按 canonical/精确重复/SimHash 近重复分类去重，用 SentenceTransformers 嵌入后经余弦相似度图聚类成事件，生成抽取式摘要并按新鲜度、来源多样性等透明指标排序。以 SQLite 存元数据、LanceDB 存向量，PM2 管理并行 worker，FastAPI 控制面配 React 面板。测试环境为 Windows + Conda。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RSS 抓取→提取→清洗→分块→去重→嵌入→聚类→摘要→排序的完整流水线
- 嵌入使用 BAAI/bge-large-en-v1.5，向量存 LanceDB，元数据存 SQLite
- SimHash 近重复检测与 canonical chunk 追踪映射
- FastAPI 控制面 + React 仪表盘监控流水线

## 适用场景

- 本地定期监测多个科技媒体的报道并聚类成事件
- 为媒体研究生成带来源 URL 和证据块的简报摘要
- 按新鲜度和来源多样性对新闻主题排序

## 场景标签

`RAG` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: Local-first news intelligence pipeline for collecting, cleaning, chunking,
> L193: Chunk embeddings use `BAAI/bge-large-en-v1.5` through SentenceTransformers.
> L197: Story clustering groups embedded canonical chunks into story candidates using a

## 星数曲线

```mermaid
xychart-beta
    title "NikitaMurasovs/MediaRAG 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7a2db7769344` · [字段定义](../../DATASET.md)*
