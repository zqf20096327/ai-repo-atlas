# abundantbeing/sourcebook

⭐ 93 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/abundantbeing/sourcebook) · 个人维护

**面向 Hermes Desktop 用户的有出处研究笔记本插件**

SourceBook 是一个 Hermes Desktop 插件，由 Python agent 端与 JavaScript 桌面端组成，将 PDF、DOCX、Markdown、CSV、JSON、YouTube 字幕、本地文件夹与网页 URL 收入本地 SQLite WAL 工作区。检索采用 FTS5 BM25 与本地语义向量经 RRF 融合，回答附带编号引用并可在 Claim Ledger 中核验事实声明与跨来源矛盾。提供 8 种交互式 Studio 输出（学习指南、双人播客、思维导图、抽认卡、测验、信息图、数据表、幻灯片），支持导出 Markdown、MP3、SVG、PPTX 等格式；未配置模型时可走本地抽取式回答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite FTS5 BM25 与本地语义向量经 RRF 融合的混合检索
- Claim Ledger 核验每句回答与跨来源数值/极性矛盾
- 8 种 Studio 格式，导出 PPTX/PDF/MP3/SVG/CSV 等
- 未配置外部模型时仍可本地抽取式回答与生成

## 适用场景

- 将多篇 PDF 和网页收进一个笔记本做有引用的问答
- 从资料生成播客音频、思维导图、幻灯片等学习材料
- 核验 AI 回答中的事实声明与来源间矛盾

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L1: SourceBook: source-grounded research notebooks and 8-format interactive Studio for Hermes Desktop
> L14: **Source-grounded research notebooks for Hermes.** SourceBook stores every notebook locally in SQLite WAL with hybr
> L80: hermes plugins install abundantbeing/sourcebook --enable

## 星数曲线

```mermaid
xychart-beta
    title "abundantbeing/sourcebook 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 49 --> 97
    line [53, 66, 74, 88, 89, 93]
```

2026-11-29 53 → 2026-12-05 93（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `361ba7181e9a` · [字段定义](../../DATASET.md)*
