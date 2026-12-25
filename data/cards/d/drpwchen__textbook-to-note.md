# drpwchen/textbook-to-note

⭐ 115 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/drpwchen/textbook-to-note) · [官网](https://drpwchen.com/posts/textbook-to-note/) · 个人维护 · 中文 README

**把个人 PDF 教材转为可检索知识库并生成全引用结构化笔记**

本地优先的 PDF/EPUB 处理管线，分三档渐进配置：仅转换（生成带页码标记、表格与图引用标记的 markdown，用 grep 检索）、加 AI 笔记工作流（由 Claude Code 技能撰写逐条引用的笔记，插图经规则化 QC 门）、再加通过配套仓库 ask-your-library 与本地嵌入模型实现跨书语义检索。核心策略是零 token 完成机械转换（PyMuPDF 提取、乱码检测、双栏阅读顺序重建、跨页表格合并），前沿模型只用于最终综合。繁体中文说明另有提供。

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

- 零 token 的本地 PDF/EPUB 转换，含静默失败检测与双栏阅读顺序重建
- 图表提取与 OCR 页面须经规则化 QC 门后才交给 AI 判断
- 每条笔记声明溯源到书籍与章节，AI 推断内容被标记
- 按 Profile A/B/C 渐进堆叠，A 档无需 RAG、索引或嵌入模型

## 适用场景

- 把数百本专业参考书转成可 grep、可检索的 markdown 库
- 让 Claude 基于自己的教材写逐条引用、含插图的学习笔记
- 多本教材间按语义跨书检索某个概念的位置

## 场景标签

`知识库管理` `RAG` `语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L5: Turn your own PDF textbooks into an AI-searchable knowledge base and structured, fully-cited notes — figures include
> L30: |**B · A + the note workflow**|An AI writes structured, per-claim-cited notes from that corpus, with figures extrac
> L59: - **Local-first, token-frugal** — the expensive AI is reserved for synthesis, never mechanical page-by-page reading

## 星数曲线

```mermaid
xychart-beta
    title "drpwchen/textbook-to-note 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-28", "2026-11-29", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 109 --> 116
    line [111, 110, 111, 112, 113, 114, 115, 115]
```

2026-11-18 111 → 2026-12-25 115（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2f7815f4fecd` · [字段定义](../../DATASET.md)*
