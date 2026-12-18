# PensiveFei/deep-read-summarize

⭐ 93 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/PensiveFei/deep-read-summarize) · 个人维护 · 中文 README

**DSH 精读插件：把书籍/论文/视频/网页整理成结构化 Markdown 笔记**

运行在 DeepSeek Harness（DSH）中的第三方插件，获取论文、书籍、视频、博客、代码仓库或网页的全文后分块阅读，合并为带 YAML frontmatter 的 Markdown 笔记，可导入 Obsidian/Notion/Logseq。内置质量检查：独立核验代理比对原文行数与逐字引文，输出 qualityPassed、sourceStatus 与 citationVerification 状态；支持本地无字幕视频转写（whisper 模型）、Token 预算分块、断点续跑与缓存。也提供 Node CLI 直连 DeepSeek 处理本地文本。作者声明为独立第三方项目，与 DeepSeek 无隶属关系。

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

- 支持论文/书籍/视频/博客/仓库/网页六类输入并生成结构化笔记
- 引文核验机制：对照原文件行数与逐字引文，输出 verified/mismatch/unverified 状态
- 无字幕视频可用本地 whisper 转写（模型 small，可配 device/cpuThreads）
- Token 与结构感知分块，支持断点续跑与跨次精读缓存

## 适用场景

- 精读 arXiv 论文并生成可回查引用位置的 Markdown 笔记
- 把长视频讲座拆解成带时间戳的内容笔记
- 阅读 GitHub 仓库并生成带文件路径与行号的项目笔记
- 将读书笔记导入 Obsidian/Notion/Logseq 管理

## 场景标签

`知识库管理` `文档解析` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L14: 这是一个运行在 DeepSeek Harness（DSH） 中的第三方精读插件。它尝试获取来源全文，将长内容分块阅读，再合并成带 YAML frontmatter 的结构化笔记。你可以把结果放进 Obsidian、Notion,L
> L12: 把论文、书籍、视频、博客文章、代码仓库或网页整理成一份**可以继续阅读、编辑和回查的 Markdown 笔记**。

## 星数曲线

```mermaid
xychart-beta
    title "PensiveFei/deep-read-summarize 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 41 --> 97
    line [45, 48, 49, 50, 52, 56, 58, 59, 60, 62, 65, 68, 71, 74, 76, 81, 82, 84, 86, 89, 93]
```

2026-11-19 45 → 2026-12-18 93（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1598fac175d7` · [字段定义](../../DATASET.md)*
