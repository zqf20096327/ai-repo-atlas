# Koloyaaa/academic-translation-toolkit

⭐ 169 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Koloyaaa/academic-translation-toolkit) · 个人维护 · 中文 README

**给留学生把外文讲义翻译成中文学案的 AI Skill 工具包**

提供四档（Lite/Plus/Pro/Max）Agent Skills，装入支持 Skills 的 AI 工具后将 PDF、DOCX、PPTX 等外文材料翻译为带目录、公式、注释、术语标注的中文学案，输出 HTML/DOCX/Markdown，Pro/Max 另支持可编辑 PPTX；Pro/Max 含 13 个模块化 Skill 与编排器、独立质量审计与逐页视觉核对流程。术语默认通过 Wikidata API 在线匹配。附本机网页助手 Babel Demo（连接用户自备模型接口）、Prompt 模板库。需要 Python 3.10+，Pro/Max 读 PPTX 需 LibreOffice。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四档 Skill 套件：Pro/Max 含 13 个模块化 Skills 与编排器按依赖决策
- 生成带文件树、大纲、阅读进度与本地笔记的 HTML 阅读器
- 通过 Wikidata API 在线做术语权威匹配，不发整份讲义
- 独立质量审计 Skill 与提示词注入防御

## 适用场景

- 留学课程的外文讲义翻译成可复习的中文学案
- 给讲义生成概念表和分级难度测验
- 需要双语对照和术语标注的文献整理

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: 本项目帮助你学习和翻译英语、法语等外文资料。你可以使用本机网页助手 Babel，也可以将翻译 Skill 安装到支持 Agent Skills 的工具中，配合 Prompt 模板使用。
> L103: 本项目需要支持 Agent Skills 的 AI 工具、Python 3.10 或更高版本，以及 AI 工具调用本地文件和 Python 的能力。Pro、Max 读取并视觉核对来源 PPTX 时需要 LibreOffice 渲

## 星数曲线

```mermaid
xychart-beta
    title "Koloyaaa/academic-translation-toolkit 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 166 --> 170
    line [167, 168, 169]
```

2026-12-16 167 → 2026-12-18 169（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d62d7da6b0ce` · [字段定义](../../DATASET.md)*
