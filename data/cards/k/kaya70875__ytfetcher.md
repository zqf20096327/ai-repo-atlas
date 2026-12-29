# kaya70875/ytfetcher

⭐ 91 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/kaya70875/ytfetcher) · [官网](https://kaya70875.github.io/ytfetcher/) · 个人维护

**批量抓取 YouTube 字幕、元数据与评论，供 NLP/ML 工作流使用**

提供 CLI 与 Python API 两种方式，从频道、播放列表、搜索结果或指定视频 ID 批量读取字幕（含时间戳）、视频元数据与评论，导出为 JSON、CSV 或 TXT。支持按标题、时长、观看数预过滤，按偏好顺序选取字幕语言、仅取人工字幕，并发请求、SQLite 缓存复用结果，失败字幕结构化记录并对瞬时失败自动重试一次。需 Python 3.11–3.13，经 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种抓取入口：频道（含 videos/shorts/streams 标签页）、播放列表、搜索、视频 ID 列表
- 并发字幕请求（默认 20）与 SQLite 缓存（可设 TTL）
- 导出前按时长/观看数/标题过滤，支持语言偏好回退与人工字幕筛选
- 辅助工具可将结果转换为适配 Pandas、HuggingFace datasets 的行式结构

## 适用场景

- 为 NLP 训练批量收集带时间戳的视频字幕数据集
- 为 RAG 流水线抓取频道内容作为知识来源
- 分析 YouTube 视频的评论数据
- 对既有视频 ID 清单批量补齐元数据与字幕

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: Fetch **YouTube transcripts, video metadata, and comments** in bulk from the command line or Python. Export channels
> L231: If you want a flat, row-based structure for ML workflows (Pandas, HuggingFace datasets, JSON/Parquet), you can use

## 星数曲线

```mermaid
xychart-beta
    title "kaya70875/ytfetcher 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 90 --> 92
    line [91, 91]
```

2026-11-30 91 → 2026-12-29 91（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `4dd8b1b786ea` · [字段定义](../../DATASET.md)*
