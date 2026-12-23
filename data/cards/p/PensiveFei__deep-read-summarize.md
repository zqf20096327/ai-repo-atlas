# PensiveFei/deep-read-summarize

⭐ 97 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/PensiveFei/deep-read-summarize) · [官网](https://pensivefei.github.io/deep-read-summarize/) · 个人维护 · 中文 README

**DSH 精读插件：把书籍论文视频网页转成结构化 Markdown 笔记**

运行在 DeepSeek Harness（DSH）中的第三方插件，通过工作流获取来源全文、分块精读并合并为带 YAML frontmatter 的结构化笔记，输出可放入 Obsidian、Notion、Logseq 的 Markdown。内置质检机制：独立核验代理给出引文证据，插件工具入口在宿主侧对照原文逐字引文，返回 qualityPassed、sourceStatus 与 citationVerification 状态；本地语音转写在本机运行，云端模型路径需配置 DEEPSEEK_API_KEY。README 明确标注生成内容需人工对照原文复核。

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

- 支持书籍（PDF/EPUB/MOBI）、论文、视频、博客、仓库、网页六类输入的解析器工作流
- 独立核验代理与宿主侧原文读取的引文核验，输出 qualityPassed/citationVerification
- Token 与结构感知分块，支持 contextBudget、断点续跑与可选 readCache
- 提供 Node CLI 直连 DeepSeek 路线，与 DSH 宿主共用 DeepRead Core

## 适用场景

- 把 arXiv 论文精读成带引文与来源状态的阅读笔记
- 对无字幕视频做本地转写后生成带时间戳的内容拆解
- 读取代码仓库生成带文件路径与行号的项目阅读笔记
- 将结果整理进 Obsidian/Notion 等个人知识库

## 场景标签

`工作流自动化` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L17: 这是一个运行在 DeepSeek Harness（DSH） 中的第三方精读插件。它尝试获取来源全文，将长内容分块阅读，再合并成带 YAML frontmatter 的结构化笔记。你可以把结果放进 Obsidian、Notion,L
> L52: 笔记通常包含概述、结构拆解、术语表、关键引用、批判性分析和应用思考。最终内容仍由模型生成，不同输入和配置可能产生不同结果。
> L145: 工作流会规范化分块范围，程序检查格式和篇幅，独立核验代理读取取得的文本并给出分块与引文证据。插件工具入口还会在宿主侧读取本次原文，对照文件实际行数和第 4 节提取出的逐字引文；读取失败、原文变化或引文不匹配时不会标为通过。结果可

## 星数曲线

```mermaid
xychart-beta
    title "PensiveFei/deep-read-summarize 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 46 --> 101
    line [50, 52, 56, 58, 59, 60, 62, 65, 68, 71, 74, 76, 81, 82, 84, 86, 89, 93, 94, 96, 97, 97]
```

2026-11-24 50 → 2026-12-23 97（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5c3e005fed34` · [字段定义](../../DATASET.md)*
