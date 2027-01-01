# kaya70875/ytfetcher

⭐ 91 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/kaya70875/ytfetcher) · [官网](https://kaya70875.github.io/ytfetcher/) · 个人维护

**给 NLP/ML 工作者批量抓取 YouTube 字幕与元数据**

以 CLI 和 Python API 两种形式运行的 YouTube 数据抓取工具：从频道、播放列表、搜索结果或指定视频 ID 批量获取字幕（带时间戳）、视频元数据与评论。支持按标题/时长/播放量预过滤、字幕语言优先级、仅取人工字幕、并发请求与代理配置，带 SQLite 字幕缓存与失败重试清单，导出 JSON/CSV/TXT，并提供扁平化为 Pandas/HuggingFace 行结构的辅助函数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种抓取入口：频道/播放列表/搜索/视频 ID 列表
- 字幕语言偏好、仅人工字幕、并发请求与代理配置
- SQLite 字幕缓存（可设 TTL）与失败自动重试一次
- 导出 JSON/CSV/TXT，可转成行结构对接 Pandas/HuggingFace

## 适用场景

- 为 NLP 语料库批量收集 YouTube 字幕文本
- 为 RAG 流程抓取视频文字内容与元数据
- 抓取评论数据做情感或舆情分析素材
- 按播放量/时长过滤后构建视频数据集

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: Fetch **YouTube transcripts, video metadata, and comments** in bulk from the command line or Python. Export channels
> L231: If you want a flat, row-based structure for ML workflows (Pandas, HuggingFace datasets, JSON/Parquet), you can use

## 星数曲线

```mermaid
xychart-beta
    title "kaya70875/ytfetcher 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 90 --> 92
    line [91, 91]
```

2026-12-02 91 → 2027-01-01 91（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1baf8e005747` · [字段定义](../../DATASET.md)*
