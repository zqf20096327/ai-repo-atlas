# Koloyaaa/academic-translation-toolkit

⭐ 174 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Koloyaaa/academic-translation-toolkit) · 个人维护 · 中文 README

**帮留学生把外文讲义翻译成中文学案的 AI Skill 工具包**

面向境外留学、中外合办与外文文献学习者，将外语讲义翻译为中文并生成 HTML/DOCX/Markdown/PPTX 学案。提供三种使用入口：本机网页助手 Babel（连接用户自备模型接口）、四档 Agent Skills（Lite/Plus/Pro/Max，Pro/Max 含 13 个模块化 Skill 与编排器）、现成 Prompt 库。术语默认经 Wikidata API 在线匹配并附条目链接；Pro/Max 在模型支持图像输入时对 PDF/PPTX 逐页视觉核对；含独立质量审计、学案挖空补全与提示词注入防御规则。运行需支持 Agent Skills 的 AI 工具与 Python 3.10+。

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

- 四档 Skill 套件：Lite/Plus 单体流程，Pro/Max 为 13 个模块化 Skill 加编排器
- 默认通过 Wikidata 公开 API 做术语匹配，每次只发送单个术语
- Pro/Max 支持逐页视觉核对 PDF/PPTX 与可编辑 PPTX 输出
- 输出 HTML 阅读器含目录、公式、阅读进度与本地笔记

## 适用场景

- 把法语/英语课程讲义翻成带术语标注的中文学案
- 考前用 Prompt 模板生成双语对照与复习测验
- 给学案加挖空补全让老师确认后再填

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: 本项目帮助你学习和翻译英语、法语等外文资料。你可以使用本机网页助手 Babel，也可以将翻译 Skill 安装到支持 Agent Skills 的工具中，配合 Prompt 模板使用。
> L23: |**Babel V0.0.2 Demo**|在本机网页连接自己的模型，聊天学习、管理对话和翻译讲义|下载试用包 · 使用说明|
> L33: 在「讲义翻译」中，可选择 Lite、Plus、Pro 或 Max，上传文件或粘贴原文，设置译文布局、注释、术语和测验等选项。支持的输入与输出格式随档位变化，详见 Babel 使用说明。

## 星数曲线

```mermaid
xychart-beta
    title "Koloyaaa/academic-translation-toolkit 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 166 --> 175
    line [167, 168, 169, 172, 174, 174]
```

2026-12-16 167 → 2026-12-22 174（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bc3ac5cf72a9` · [字段定义](../../DATASET.md)*
