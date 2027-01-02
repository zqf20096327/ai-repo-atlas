# Koloyaaa/academic-translation-toolkit

⭐ 196 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Koloyaaa/academic-translation-toolkit) · 个人维护 · 中文 README

**面向留学/文献场景的外文讲义翻译 Skill 工具包**

将外文讲义翻译为中文学案的工具包，提供三种入口：可安装到支持 Agent Skills 的 AI 工具（Claude Code、Codex 等）的四档 Skill（Lite/Plus/Pro/Max）、Prompt 模板库，以及本机网页助手 Babel Demo。Pro/Max 含 13 个模块化 Skill，由编排器按依赖决定阶段；支持 PDF/PPTX/DOCX/TXT 读入，输出 HTML/DOCX/Markdown/PPTX；术语经 Wikidata API 在线匹配，含独立质量审计、挖空补全、测验生成与提示词注入防御。需要 Python 3.10+ 与支持 Skills 的宿主。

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

- 四档 Skill（Lite/Plus/Pro/Max），Pro/Max 为 13 个模块化 Skill 加编排器
- 术语默认经 Wikidata 公开 API 在线匹配并附条目链接
- 输出带目录、公式与阅读进度的 HTML 阅读器，及 DOCX/可编辑 PPTX
- 独立质量审计 Skill 与提示词注入防御测试用例

## 适用场景

- 把留学课程的外文讲义翻译成中文学案复习
- 为 PPTX/PDF 讲义生成带术语标注的双语对照材料
- 给讲义自动配基础到高难的测验题

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: 本项目帮助你学习和翻译英语、法语等外文资料。你可以使用本机网页助手 Babel，也可以将翻译 Skill 安装到支持 Agent Skills 的工具中，配合 Prompt 模板使用。
> L24: |**Agent Skills**|在支持 Skills 的 AI 工具中按档位处理外文讲义|选择档位 · 安装|
> L109: 本项目需要支持 Agent Skills 的 AI 工具、Python 3.10 或更高版本，以及 AI 工具调用本地文件和 Python 的能力。Pro、Max 读取并视觉核对来源 PPTX 时需要 LibreOffice 渲

## 星数曲线

```mermaid
xychart-beta
    title "Koloyaaa/academic-translation-toolkit 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 165 --> 197
    line [167, 168, 169, 172, 174, 177, 179, 183, 190, 195, 195]
```

2026-12-16 167 → 2027-01-02 195（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5cb133944b0e` · [字段定义](../../DATASET.md)*
