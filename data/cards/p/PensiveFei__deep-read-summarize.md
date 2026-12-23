# PensiveFei/deep-read-summarize

⭐ 97 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/PensiveFei/deep-read-summarize) · [官网](https://pensivefei.github.io/deep-read-summarize/) · 个人维护 · 中文 README

**DSH 精读插件：把书、论文、视频、网页转成结构化笔记**

运行在 DeepSeek Harness（DSH）中的第三方插件，获取论文、书籍、视频、博客、仓库或网页的全文，分块精读后合并为带 YAML frontmatter 的 Markdown 笔记，可放入 Obsidian/Notion/Logseq。内置质量检查机制：程序检查格式与篇幅，独立核验代理比对逐字引文与原文行号，输出 qualityPassed、sourceStatus 与 citationVerification 等状态；也提供 Node CLI 本地文本精读路径。README 明确说明其为独立第三方项目，与 DeepSeek 无隶属关系，且笔记可能遗漏或误解原文。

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

- 支持书籍/论文/视频/博客/仓库/网页六类输入，分块精读合并为 Markdown 笔记
- 引文核验机制：对照原文行号验证逐字引用，报告 qualityPassed/sourceStatus/citationVerification
- Token 与结构感知分块，可按模型上下文预算配置 maxChunks 与 contextBudget
- 无字幕视频可本地转写（whisper small，可配置设备与线程）

## 适用场景

- 精读 arXiv 论文并生成可回查的阅读笔记
- 把讲座视频自动字幕整理成带时间戳的内容拆解
- 对开源仓库生成带文件路径与行号的项目阅读笔记
- 将结果导入 Obsidian 等工具做个人知识管理

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L17: 这是一个运行在 DeepSeek Harness（DSH） 中的第三方精读插件。它尝试获取来源全文，将长内容分块阅读，再合并成带 YAML frontmatter 的结构化笔记。你可以把结果放进 Obsidian、Notion,L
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c8e101408083` · [字段定义](../../DATASET.md)*
