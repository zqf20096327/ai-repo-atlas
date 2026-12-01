# drpwchen/textbook-to-note

⭐ 112 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/drpwchen/textbook-to-note) · [官网](https://drpwchen.com/posts/textbook-to-note/) · 个人维护 · 中文 README

**把自有 PDF 教材转成可 AI 检索知识库与带引用笔记的本地流水线**

面向医疗等专业学习者的本地 PDF/EPUB 处理管线：PyMuPDF 提取文本并检测静默失败页（仅坏页走 OCR）、双栏阅读顺序重建、书签分章与清单校验、表格提取经规则 QC 门控与跨页合并，生成带页码标记的 markdown 语料库。可选配置叠加 AI 写作技能（按模板产出逐条引用的笔记、图表经 QC 提取）与配套仓库 ask-your-library 的语义检索。Profile A 无需 GPU、无需 ollama、无需索引。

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

- 五阶段管线：转换→分章→表格→引用→AI 综合，重活零 LLM token
- 静默失败检测与 OCR 分流、双栏阅读顺序重建
- 图表裁剪与 OCR 页经规则 QC 门控后才由 AI 判定
- 每条笔记声明可溯源到书名+章节，AI 推断内容被标记

## 适用场景

- 把几十上百本教材转成可 grep 的 markdown 语料
- 让 AI 按我自己的笔记模板从教材生成结构化笔记
- 跨书语义检索'这个概念在哪本书里'

## 场景标签

`文档解析` `知识库管理` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Turn your own PDF textbooks into an AI-searchable knowledge base and structured, fully-cited notes — figures include
> L29: |**A · Converter only**|Your PDFs/EPUBs as clean, greppable markdown with page markers, tables, and figure-referenc

## 星数曲线

```mermaid
xychart-beta
    title "drpwchen/textbook-to-note 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-28", "2026-11-29", "2026-12-01"]
    y-axis "stars" 106 --> 113
    line [108, 109, 107, 110, 111, 110, 111, 112, 112]
```

2026-10-29 108 → 2026-12-01 112（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `904f5d262526` · [字段定义](../../DATASET.md)*
