# abundantbeing/sourcebook

⭐ 112 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/abundantbeing/sourcebook) · 个人维护

**为 Hermes Desktop 提供带出处的本地研究笔记本插件**

Hermes Desktop 插件，由 Python agent 与 JavaScript 桌面两部分组成：将 PDF、DOCX、Markdown、CSV、JSON、YouTube 字幕、本地文件夹与网页 URL 收入本地 SQLite（WAL）工作区，用 FTS5 BM25 与本地语义向量做混合检索（RRF 融合），每个回答以编号引用标注来源段落，并用 Claim Ledger 核验事实声明与跨来源矛盾。可将笔记生成为 8 种 Studio 格式（学习指南、双主播播客音频、思维导图、闪卡、测验、信息图、数据表、幻灯片），支持 .pptx/.pdf/.mp3 等导出；未配置模型时以本地抽取方式回退生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：SQLite FTS5 BM25 + 本地语义向量，RRF 融合，支持 Exact/Regex 与多遍 Deep Find
- Claim Ledger 逐句核验声明并自动扫描跨来源数值与极性矛盾
- 8 种 Studio 格式生成与多格式导出（PPTX/PDF/MP3/SVG/Anki TSV 等）
- 无外部模型时以 Local extractive 方式本地回答与生成

## 适用场景

- 把论文、网页、视频字幕汇总到本地工作区做带引用的问答
- 将文献库生成学习指南、播客音频或幻灯片
- 审计多来源资料中的事实声明与矛盾

## 场景标签

`RAG` `文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5:  Run on any model configured in Hermes, audit claims and cross-source contradictions, and generate eight interactive
> L14: **Source-grounded research notebooks for Hermes.** SourceBook stores every notebook locally in SQLite WAL with hybr
> L25: - **Works with any Hermes model.** Opens Hermes Desktop's native `ModelCatalogMenu` directly in the topbar so you c

## 星数曲线

```mermaid
xychart-beta
    title "abundantbeing/sourcebook 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 86 --> 114
    line [88, 89, 93, 95, 96, 97, 98, 99, 103, 105, 107, 110, 111, 112, 112]
```

2026-12-03 88 → 2027-01-01 112（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `d3acfc998610` · [字段定义](../../DATASET.md)*
