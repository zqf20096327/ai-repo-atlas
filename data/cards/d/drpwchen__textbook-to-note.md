# drpwchen/textbook-to-note

⭐ 115 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/drpwchen/textbook-to-note) · [官网](https://drpwchen.com/posts/textbook-to-note/) · 个人维护 · 中文 README

**把个人 PDF 教材转为 AI 可检索知识库并生成带引注的结构化笔记**

本地优先的流水线工具：将 PDF 教材转换为文本并抽查校对（对比页面图像与文本，自动重做坏页），存入 corpus 知识库后由 Claude Code 依工作流生成带书名/章节/印刷页码引注、含插图提取的 Markdown 与 HTML 笔记。转换环节不经 LLM，仅校对与综合环节消耗 Claude 配额；另有免安装的 NotebookLM 提示词路线与不依赖 Claude 的纯命令转换回退。面向不想写程序的读者（Windows/Mac），需付费 Claude 计划；密码保护 PDF 不支持，扫描版处理成本更高。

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

- PDF→文本转换 + 图像抽查校对，坏页自动重做并标记
- 笔记含书名/章节/印刷页码引注与插图提取，附 HTML 版
- 本地优先：转换零 LLM token，仅校对与综合消耗 Claude 配额
- 提供免安装 NotebookLM 提示词路线与纯命令回退

## 适用场景

- 把医学生教材转成可提问的知识库并生成复习笔记
- 为旧扫描版 PDF 教材重建可选择的文本层
- 零编程经验按步骤在约 30 分钟内完成第一份笔记

## 场景标签

`知识库管理` `RAG` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: Turn your own PDF textbooks into an AI-searchable knowledge base and structured, fully-cited notes — figures include
> L44: |**Cost**|The tool is free. Checking a book and writing notes use Claude Code, which needs a paid Claude plan (Pro 

## 星数曲线

```mermaid
xychart-beta
    title "drpwchen/textbook-to-note 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-11-29", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 109 --> 116
    line [110, 111, 112, 113, 114, 115, 115]
```

2026-11-19 110 → 2026-12-26 115（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bb0bda7e90e3` · [字段定义](../../DATASET.md)*
