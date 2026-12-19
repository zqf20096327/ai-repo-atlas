# Koloyaaa/academic-translation-toolkit

⭐ 172 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Koloyaaa/academic-translation-toolkit) · 个人维护 · 中文 README

**把外文讲义翻译成中文网页学案的 AI Skills 工具包**

面向留学、中外合办及外文文献学习场景的翻译工具包，含 Lite/Plus/Pro/Max 四档 Skill 套件、Prompt 库和本机网页助手 Babel Demo。将 PDF、DOCX、PPTX 等材料翻译为中文学案，输出 HTML 阅读器、DOCX、Markdown、可编辑 PPTX，并支持术语 Wikidata 在线查询、智能填空、分级测验、翻译偏好保存与提示词注入防御；Pro/Max 采用 13 个模块化 Skills 编排与独立质量审计。使用需自备支持 Agent Skills 的 AI 工具、Python 3.10+ 与自己的模型接口。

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

- Lite/Plus/Pro/Max 四档 Skill 套件，Pro/Max 含 13 个模块化 Skills 与编排器
- 术语默认经 Wikidata 公开 API 在线匹配，附条目链接
- 输出 HTML 学案阅读器（目录、公式、阅读进度、本地笔记）
- 提示词注入防御规则与测试用例

## 适用场景

- 留学或中外合办课程讲义翻译成中文学习材料
- 外文文献预习和考前复习时生成双语对照与测验
- 需要术语权威标注的学术资料中文阅读

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: 本项目帮助你学习和翻译英语、法语等外文资料。你可以使用本机网页助手 Babel，也可以将翻译 Skill 安装到支持 Agent Skills 的工具中，配合 Prompt 模板使用。
> L24: |**Agent Skills**|在支持 Skills 的 AI 工具中按档位处理外文讲义|选择档位 · 安装|
> L165: Pro 和 Max 支持 PDF、PPTX、DOCX、TXT 和纯文本。处理 PDF/PPTX 时，如果当前模型支持图像输入且 AI 工具能传递页图像素，必须逐页核对；只有明确没有图像输入能力时，才记录 `SKIPPED_NO_

## 星数曲线

```mermaid
xychart-beta
    title "Koloyaaa/academic-translation-toolkit 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 166 --> 173
    line [167, 168, 169, 172]
```

2026-12-16 167 → 2026-12-19 172（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `20482c471c28` · [字段定义](../../DATASET.md)*
