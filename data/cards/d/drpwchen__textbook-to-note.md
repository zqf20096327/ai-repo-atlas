# drpwchen/textbook-to-note

⭐ 115 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/drpwchen/textbook-to-note) · [官网](https://drpwchen.com/posts/textbook-to-note/) · 个人维护 · 中文 README

**把 PDF 教材转成可 AI 检索知识库并生成带引用笔记的本地流水线**

面向需要处理大量教材的读者（作者背景为医学），提供三档递进使用方式：A 档仅做 PDF/EPUB 到 markdown 的确定性转换（含列序还原、静默乱码检测、表格门控），用 grep 即可检索；B 档加入 skills 与工作流，由 AI 按模板撰写逐句带引用的结构化笔记，插图经规则 QC 门控提取；C 档通过配套仓库 ask-your-library 与本地嵌入模型增加语义检索。设计上本地优先，重型处理不消耗 LLM token，仅综合阶段使用前沿模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF/EPUB 转换零 token：PyMuPDF 提取、双栏阅读序重建、静默乱码检测路由 OCR
- 插图与 OCR 页均先过规则 QC 再交 AI 判断
- 笔记逐句溯源到书与章节，AI 推断内容被标记
- 语料格式 t2n-corpus/1 由配套仓库 ask-your-library 建索引

## 适用场景

- 把数百本教材转成可检索、可被 AI 引用的 markdown 语料
- 让 AI 按自己的笔记模板批量生成结构化读书笔记
- 跨多本书按语义检索概念出处

## 场景标签

`工作流自动化` `知识库管理` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L29: |**A · Converter only**|Your PDFs/EPUBs as clean, greppable markdown with page markers, tables, and figure-referenc
> L30: |**B · A + the note workflow**|An AI writes structured, per-claim-cited notes from that corpus, with figures extrac
> L31: |**C · B + semantic search**|Cross-book retrieval by meaning rather than keyword — worth it once "which book was th

## 星数曲线

```mermaid
xychart-beta
    title "drpwchen/textbook-to-note 星数(近 8 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-28", "2026-11-29", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 109 --> 116
    line [111, 110, 111, 112, 113, 114, 115, 115]
```

2026-11-17 111 → 2026-12-24 115（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7c60b4702392` · [字段定义](../../DATASET.md)*
