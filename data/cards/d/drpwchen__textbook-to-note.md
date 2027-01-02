# drpwchen/textbook-to-note

⭐ 115 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/drpwchen/textbook-to-note) · [官网](https://drpwchen.com/posts/textbook-to-note/) · 个人维护 · 中文 README

**把自有 PDF 教材转成可 AI 问答、带引注的知识库与结构化笔记**

面向非程序员的本地优先工具链：本机程序将 PDF 教材转为文本并入库，AI（Claude Code）负责需要视觉与判断的环节——逐页比对文本与图像、重做错误页、抽取插图，并按模板综合生成带书名/章节/印刷页码引注的 Markdown 与 HTML 笔记。支持无安装路线（Gemini Notebook）作为替代。依赖付费 Claude 计划；页面图像与文本会发送给 Anthropic；纯图片 PDF 可选本机或在线识别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐页文本-图像比对与错误页自动重做（自测 42 个错页找出 38 个）
- 笔记每条要点带书名、章节与印刷页码引注，含提取的插图
- 发送前的患者数据本地检查流程，可指定跳过的页
- 无安装路线：浏览器 + Google 账号 + NotebookLM 即可使用

## 适用场景

- 把自己的医学/科学教材整理成可检索问答的知识库
- 为教材章节生成带页码引注、可核查的学习笔记
- 在不上传整本书的前提下本地转换 PDF 并逐页校验

## 场景标签

`知识库管理` `OCR` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Turn your own PDF textbooks into an AI-searchable knowledge base and structured, fully-cited notes — figures include
> L44: |**Cost**|The tool is free. Checking a book and writing notes use Claude Code, which needs a paid Claude plan (Pro 
> L36: No programming needed. Once it is installed, one sentence to Claude ("make this book readable for you and put it in

## 星数曲线

```mermaid
xychart-beta
    title "drpwchen/textbook-to-note 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-12-13", "2026-12-20", "2026-12-21", "2027-01-02"]
    y-axis "stars" 109 --> 116
    line [110, 111, 112, 113, 114, 115, 115]
```

2026-11-25 110 → 2027-01-02 115（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ba3b2b1b7522` · [字段定义](../../DATASET.md)*
