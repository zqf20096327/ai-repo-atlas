# Koloyaaa/academic-translation-toolkit

⭐ 183 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Koloyaaa/academic-translation-toolkit) · 个人维护 · 中文 README

**面向留学生的外文讲义翻译 Skill 工具包**

将外文讲义翻译为中文学案的 Agent Skills 工具包，分 Lite/Plus/Pro/Max 四档：输入 PDF/DOCX/TXT/PPTX，输出带目录、公式、阅读进度的 HTML 阅读器及 DOCX/Markdown/PPTX。Pro/Max 由 13 个模块化 Skill 组成，含编排器、独立质量审计与逐页视觉核对；术语默认经 Wikidata API 在线匹配。需宿主 AI 工具支持 Agent Skills 并能调用本地 Python，另提供本机网页助手 Babel Demo。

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

- 四档 Skill 套件，Pro/Max 含 13 个模块化 Skill 与编排器
- 术语默认通过 Wikidata 公开 API 在线匹配并附条目链接
- 支持学案挖空补全、分级注释与测验生成，附独立质量审计 Skill
- HTML 学案阅读器带文件树、大纲、阅读进度与本地笔记保存

## 适用场景

- 把课程讲义翻译成可复习的中文学案
- 考前生成双语对照与挖空补全练习
- 处理含公式和插图的 PPTX/PDF 讲义并核对视觉内容

## 场景标签

 · 领域:教育/学术工具

## 证据(README 行号)

> L7: 本项目帮助你学习和翻译英语、法语等外文资料。你可以使用本机网页助手 Babel，也可以将翻译 Skill 安装到支持 Agent Skills 的工具中，配合 Prompt 模板使用。
> L33: 在「讲义翻译」中，可选择 Lite、Plus、Pro 或 Max，上传文件或粘贴原文，设置译文布局、注释、术语和测验等选项。支持的输入与输出格式随档位变化，详见 Babel 使用说明。
> L109: 本项目需要支持 Agent Skills 的 AI 工具、Python 3.10 或更高版本，以及 AI 工具调用本地文件和 Python 的能力。Pro、Max 读取并视觉核对来源 PPTX 时需要 LibreOffice 渲

## 星数曲线

```mermaid
xychart-beta
    title "Koloyaaa/academic-translation-toolkit 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 166 --> 184
    line [167, 168, 169, 172, 174, 177, 179, 183, 183]
```

2026-12-16 167 → 2026-12-26 183（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1e3c53f9c940` · [字段定义](../../DATASET.md)*
