# HuanPP/TeXDeck

⭐ 13 · Python · NOASSERTION · 推送 2026-11-21 · [GitHub](https://github.com/HuanPP/TeXDeck) · 个人维护 · 中文 README

**将 PDF 转为溯源学习笔记、模拟考卷与 Beamer 幻灯片**

面向学生与研究者的 LaTeX 学习工具：从 PDF 或粘贴文本生成带页码溯源的学习笔记（双击互跳源页与笔记）、依据弱项出题的模拟考试（浏览器内逐题作答、按主题计算掌握度）、PDF 转 Beamer 幻灯片（七套模板、可导出 PPTX），以及带 coding agent 的 LaTeX 写作工作区。模型侧依赖用户已有的 ChatGPT、Claude 或 Antigravity 订阅，或任意 OpenAI 兼容视觉模型 API key；页面以图像送入模型，纯文本模型不可用。桌面版自带 TeX 引擎，无需另装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 笔记标题记录来源页码，双击在笔记与源 PDF 间互跳
- 模拟考卷按弱项主题生成，浏览器内逐题批改并计掌握度
- PDF 一键生成 Beamer 幻灯片，文本可编辑导出 PPTX
- 无需 API key，直接复用 ChatGPT/Claude/Antigravity 订阅

## 适用场景

- 把课程讲义 PDF 整理成可回溯原文的复习笔记
- 针对自己薄弱知识点生成整套模拟卷并逐题练习
- 把论文或报告转成 Beamer 演示幻灯片
- 与 coding agent 协作撰写 LaTeX 论文并在 Overleaf 打开

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  Study notes linked to the source, mock exams that adapt to your weak topics, Beamer decks, and a LaTeX workspace wh
> L48: Create a notebook from one or more PDFs, or pasted text. The model reads the pages as images, so equations, tables 
> L122: **No API key needed.** Click the model button in the top bar. It lists four ways to run the model; you can switch 

## 星数曲线

```mermaid
xychart-beta
    title "HuanPP/TeXDeck 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `01b6b542b77e` · [字段定义](../../DATASET.md)*
