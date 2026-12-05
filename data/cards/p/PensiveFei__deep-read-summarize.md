# PensiveFei/deep-read-summarize

⭐ 68 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/PensiveFei/deep-read-summarize) · 个人维护 · 中文 README

**DSH 精读插件：把书籍论文视频网页转成结构化 Markdown 笔记**

运行在 DeepSeek Harness（DSH）宿主中的第三方插件：获取论文、书籍、视频、博客、代码仓库或网页的全文，分块阅读后合并为带 YAML frontmatter 的结构化笔记，可导入 Obsidian/Notion 等工具。内置质量核验机制：独立核验代理检查分块与逐字引文，输出 sourceStatus、citationVerification 等状态字段；扫描 PDF 不内置 OCR，视频无字幕时可调用本地转写模型。安装需先部署 DSH Desktop 并通过其 CLI 添加插件，运行依赖宿主内配置的模型与权限。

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

- 支持书籍（PDF/EPUB/MOBI）、论文（arXiv/PDF/HTML）、视频、博客、仓库、网页六类输入
- 分块阅读 + 独立核验代理逐字引文核验，输出 qualityPassed 与 citationVerification 状态
- 无字幕视频可用本地转写模型（可配置 whisper 模型规格、设备与线程）
- 支持断点续跑、精读块缓存、简洁模式等 17 项配置选项

## 适用场景

- 把 arXiv 论文整理成带引文和出处的精读笔记
- 为视频讲座生成带时间戳的内容拆解
- 阅读 GitHub 仓库并获得带文件路径与行号的项目笔记
- 将笔记批量沉淀到 Obsidian/Notion 知识库

## 场景标签

`知识库管理` `语音识别` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L12: 这是一个运行在 DeepSeek Harness（DSH） 中的第三方精读插件。它尝试获取来源全文，将长内容分块阅读，再合并成带 YAML frontmatter 的结构化笔记。你可以把结果放进 Obsidian、Notion,L
> L41: 笔记通常包含概述、结构拆解、术语表、关键引用、批判性分析和应用思考。最终内容仍由模型生成，不同输入和配置可能产生不同结果。

## 星数曲线

```mermaid
xychart-beta
    title "PensiveFei/deep-read-summarize 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 32 --> 71
    line [37, 35, 41, 43, 45, 48, 49, 50, 52, 56, 58, 59, 60, 62, 65, 68]
```

2026-11-02 37 → 2026-12-05 68（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `8cf5ac0b1761` · [字段定义](../../DATASET.md)*
