# PensiveFei/deep-read-summarize

⭐ 96 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/PensiveFei/deep-read-summarize) · [官网](https://pensivefei.github.io/deep-read-summarize/) · 个人维护 · 中文 README

**DSH 精读插件：把书籍论文视频网页整理成结构化 Markdown 笔记**

运行在 DeepSeek Harness（DSH）中的第三方精读插件，获取书籍、论文、视频、博客、仓库或网页的全文，分块阅读后合并为带 YAML frontmatter 的结构化 Markdown 笔记，可放入 Obsidian、Notion、Logseq。内置质量检查机制：独立核验代理给出分块与引文证据，宿主侧对照原文行数核验逐字引文，输出 qualityPassed、sourceStatus、citationVerification 等状态。支持 DSH 托管模型与直连 DeepSeek 两条路线，另提供 Node CLI 处理本地文本；不支持 ChatGPT/Claude 宿主与独立 OpenAI/Anthropic Provider。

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

- 支持书籍（PDF/EPUB/MOBI）、论文（arXiv/PDF/HTML）、视频字幕、博客、仓库、网页六类输入
- 引文核验：宿主侧读取原文对照逐字引文，报告 verified/mismatch/unverified 状态
- Token 与结构感知分块，contextBudget 按模型容量预算，不能覆盖原文时显式报错
- 视频无字幕时可选本地转写，支持 whisperModel、device、转写缓存与断点续跑

## 适用场景

- 把 arXiv 论文精读成带研究问题、方法、结论的阅读笔记
- 将讲座视频字幕整理成带时间戳的内容拆解
- 阅读 GitHub 仓库生成含文件路径与行号的项目笔记
- 把笔记导入 Obsidian/Notion 继续阅读与回查

## 场景标签

`文档解析` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L14: 这是一个运行在 DeepSeek Harness（DSH） 中的第三方精读插件。它尝试获取来源全文，将长内容分块阅读，再合并成带 YAML frontmatter 的结构化笔记。你可以把结果放进 Obsidian、Notion,L
> L142: 工作流会规范化分块范围，程序检查格式和篇幅，独立核验代理读取取得的文本并给出分块与引文证据。插件工具入口还会在宿主侧读取本次原文，对照文件实际行数和第 4 节提取出的逐字引文；读取失败、原文变化或引文不匹配时不会标为通过。结果可

## 星数曲线

```mermaid
xychart-beta
    title "PensiveFei/deep-read-summarize 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 41 --> 98
    line [45, 48, 49, 50, 52, 56, 58, 59, 60, 62, 65, 68, 71, 74, 76, 81, 82, 84, 86, 89, 93, 94]
```

2026-11-20 45 → 2026-12-19 94（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d0ccbd53b87c` · [字段定义](../../DATASET.md)*
