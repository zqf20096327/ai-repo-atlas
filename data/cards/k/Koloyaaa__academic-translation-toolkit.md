# Koloyaaa/academic-translation-toolkit

⭐ 168 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Koloyaaa/academic-translation-toolkit) · 个人维护 · 中文 README

**面向留学生的外文讲义中文学案翻译 Skill 工具包**

以 Agent Skills 形式分发的外文资料翻译工具包，分 Lite/Plus/Pro/Max 四档：读取 PDF、DOCX、TXT、PPTX（Pro/Max）后翻译为带目录、公式、阅读进度的 HTML 学案，并可输出 DOCX、Markdown、可编辑 PPTX；支持术语经 Wikidata API 在线权威匹配与注释、学案挖空补全、分级测验、独立质量审计与逐页视觉核对（依赖宿主模型图像输入能力）。另含本机网页助手 Babel Demo，需自备模型接口。运行前提为支持 Agent Skills 的 AI 工具与 Python 3.10+。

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
- Wikidata API 在线术语匹配与多语种候选注译
- 独立质量审计 Skill 与逐页视觉核对流程
- 输出 HTML 阅读器/DOCX/Markdown/PPTX，偏好保存与提示词注入防御

## 适用场景

- 把课程讲义翻译成可做笔记的中文学案
- 为外文文献生成双语对照与概念表
- 考前用挖空补全和分级测验复习
- 在 Claude Code 等工具中按档位处理外文材料

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: 本项目帮助你学习和翻译英语、法语等外文资料。你可以使用本机网页助手 Babel，也可以将翻译 Skill 安装到支持 Agent Skills 的工具中，配合 Prompt 模板使用。
> L103: 本项目需要支持 Agent Skills 的 AI 工具、Python 3.10 或更高版本，以及 AI 工具调用本地文件和 Python 的能力。Pro、Max 读取并视觉核对来源 PPTX 时需要 LibreOffice 渲
> L146: Lite 和 Plus 使用旧版单体流程处理讲义；Plus 在交付前调用独立质量审计 Skill。Pro 和 Max 根据材料选择读取方式，翻译正文，按需生成测验，经质量审计 Skill 审计后发布所选格式。

## 星数曲线

```mermaid
xychart-beta
    title "Koloyaaa/academic-translation-toolkit 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 166 --> 169
    line [167, 168]
```

2026-12-16 167 → 2026-12-17 168（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c123cf2d19cd` · [字段定义](../../DATASET.md)*
