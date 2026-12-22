# PensiveFei/deep-read-summarize

⭐ 97 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/PensiveFei/deep-read-summarize) · [官网](https://pensivefei.github.io/deep-read-summarize/) · 个人维护 · 中文 README

**DSH 精读插件：把书籍/论文/视频/网页转成结构化 Markdown 笔记**

运行在 DeepSeek Harness（DSH）中的第三方插件，将论文、书籍（PDF/EPUB/MOBI）、视频、博客、代码仓库或网页分块阅读后合并为带 YAML frontmatter 的 Markdown 笔记，可放入 Obsidian/Notion/Logseq。内置质量检查机制：程序检查格式与篇幅、独立核验代理给出引文证据、宿主侧对照原文核验逐字引文，输出 qualityPassed/citationVerification/sourceStatus 等字段，并在笔记中标注来源完整性与待核验提示。0.9.0 起提供 Node CLI，支持直连 DeepSeek。README 明确其为独立第三方项目，与 DeepSeek 官方无隶属关系。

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

- 支持书籍、论文、视频、博客、仓库、网页六类输入，输出带 frontmatter 的结构化笔记
- 多级质检：程序检查 + 独立核验代理 + 宿主侧逐字引文对照
- Token 与结构感知分块，支持 contextBudget、断点续跑与本地转写缓存
- 0.9.0 起提供 Node CLI，可直连 DeepSeek 或经 DSH 托管模型

## 适用场景

- 把 arXiv 论文整理成含方法、结论、局限与引文证据的阅读笔记
- 为无字幕视频做本地转写并生成带时间戳的内容拆解
- 读取 GitHub 仓库生成带文件路径与行号的项目阅读笔记
- 将精读结果存入 Obsidian/Notion 等知识库后续编辑回查

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: 把论文、书籍、视频、博客文章、代码仓库或网页整理成一份**可以继续阅读、编辑和回查的 Markdown 笔记**。
> L15: 这是一个运行在 DeepSeek Harness（DSH） 中的第三方精读插件。它尝试获取来源全文，将长内容分块阅读，再合并成带 YAML frontmatter 的结构化笔记。你可以把结果放进 Obsidian、Notion,L
> L50: 笔记通常包含概述、结构拆解、术语表、关键引用、批判性分析和应用思考。最终内容仍由模型生成，不同输入和配置可能产生不同结果。

## 星数曲线

```mermaid
xychart-beta
    title "PensiveFei/deep-read-summarize 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 46 --> 101
    line [50, 52, 56, 58, 59, 60, 62, 65, 68, 71, 74, 76, 81, 82, 84, 86, 89, 93, 94, 96, 97, 97]
```

2026-11-23 50 → 2026-12-22 97（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `333a0cf9cc62` · [字段定义](../../DATASET.md)*
