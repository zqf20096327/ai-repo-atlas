# AIPMAndy/PPTskill

⭐ 65 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/AIPMAndy/PPTskill) · [官网](https://github.com/AIPMAndy/PPTskill) · 个人维护 · 中文 README

**给 Claude Code/Cursor 用户的可编辑 PPTX 生成 Skill**

基于 hugohe3/ppt-master 二次开发的 AI Skill，把 PDF、DOCX、网页或 Markdown 转为含 DrawingML 对象的原生可编辑 PPTX，元素可直接编辑而非图片/SVG 嵌入。提供 10+ 风格模板、SVG 生成、图标嵌入与演讲者备注流程，examples/ 含 15 个项目 229 页示例。以 Python 脚本运行，也可作为 Claude Code/OpenClaw 的 Skill 在对话中调用；需 Python 3.9+，Node.js 与 Pandoc 可选，打开文件需 Office 2016+ 或 WPS，图像生成需自行配置 GEMINI/OPENAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输出原生 DrawingML 对象，PPTX 元素可直接编辑
- 支持 PDF/DOCX/URL/Markdown 四种输入格式
- 10+ 模板风格，示例库含 15 个项目 229 页
- 可作为 Claude Code 与 OpenClaw 的 Skill 集成

## 适用场景

- 从季度报告或论文快速生成可编辑的汇报 PPT
- 做答辩、路演、培训课件时套用现成模板风格
- 在 Claude Code 或 OpenClaw 里用对话直接产出 PPT

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: > **TL;DR｜一句话**：PPTskill 是一个生成原生可编辑 PPTX 的 AI Skill，基于 ppt-master 二次开发。适合需要快速做汇报、答辩、产品发布演示的人。它把 PDF、DOCX、网页或 Markdo
> L49: **核心差异**：输出的是**真正的 PowerPoint 对象**（DrawingML），不是图片或 SVG 嵌入。点击任何元素都可以直接编辑。

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/PPTskill 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-16", "2027-01-02"]
    y-axis "stars" 60 --> 66
    line [61, 62, 63, 64, 65, 65]
```

2026-12-04 61 → 2027-01-02 65（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7cb037de0bca` · [字段定义](../../DATASET.md)*
